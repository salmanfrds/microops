# MicroOps SwiftUI Migration Plan (MVVM Architecture — Rental Only)

> **Scope:** Single-user native SwiftUI app (full feature access, no profile/PIN switcher) with multi-user-ready architecture, focused exclusively on **Rental** products & orders across the **4 active sidebar features** from the Vue 3 + Pinia + Firebase web app: **Dashboard**, **Finance**, **Sales & Orders**, and **Products**.

---

## 1. Executive Summary & Architectural Goals

| Dimension | Current Web App (Vue 3) | Target SwiftUI App (iOS 17+ / iPadOS) |
| :--- | :--- | :--- |
| **Architecture** | Pinia stores + Vue composables + SFC views | **MVVM** (`@Observable` ViewModels + Protocol-backed Repositories + pure SwiftUI Views) |
| **Auth & Users** | Firebase Auth + Netflix-style `/select-profile` + 4-digit PIN + role-gated routes/sidebar | **Single-user direct login/signup** with full access (`Owner`); **no profile picker or PIN gate** |
| **Multi-User Scalability** | Coupled to `authStore.user.role` and `SelectProfile.vue` | Abstracted behind `SessionContext`, `BusinessScope`, and `FeatureAccessPolicy` so multi-user can be re-enabled additively |
| **Product Domain** | Services + Rentals (`type: 'Service' | 'Rental'`) | **Rental-only** (`type: "Rental"`). Service creation, scheduling, and service order lifecycles are excluded |
| **Core Scope** | 4 active sidebar modules (`Dashboard`, `Finance`, `Sales & Orders`, `Products`) + hidden `Customers` / `Discounts` | **4 primary tabs/sidebar sections** (`Dashboard`, `Finance`, `Sales & Orders`, `Products`) + lightweight supporting read-only hooks for `Customers`/`Discounts` in Sales POS |
| **Backend & Storage** | Firebase Auth, Cloud Firestore (`vuefire`), Firebase Storage | `firebase-ios-sdk` (`FirebaseAuth`, `FirebaseFirestore`, `FirebaseStorage`) with `AsyncStream` real-time listeners |
| **Charts & PDF** | `chart.js` + `jspdf` / `jspdf-autotable` | Native **Swift Charts** (`BarMark`, `LineMark`, `AreaMark`, `SectorMark`) + **`UIGraphicsPDFRenderer` / `PDFKit`** + native `ShareLink` |
| **Currency** | Hardcoded Indonesian Rupiah (`IDR` / `Rp`) | Hardcoded `IDR` (`Rp` prefix, `id_ID` grouping) via a shared `CurrencyFormatter` |

---

## 2. Single-User Design & Multi-User Scalability Strategy

### 2.1 What Changes for Single-User (Phase 1)
1. **Skip `/select-profile` & PIN Entry:** After Firebase Email/Password authentication succeeds, the app resolves the business immediately (`businessId = firebaseUser.uid`) and enters either **Onboarding** (if `onboardingCompleted == false`) or the **Main App Shell**.
2. **All 4 Features Unlocked:** Remove role-based hiding/blocking (`Owner`, `Manager`, `Cashier` route guards and `AccessDenied` / `FeatureLocked` views are not needed in Phase 1).
3. **Firestore Schema Compatibility Preserved:**
   - Signup still creates `businesses/{uid}` and `businesses/{uid}/profiles/owner` (with `role: "Owner"` and an empty or optional `pin`) so existing web Firestore security rules and data structures remain compatible.
   - Ledger entries still record `loggedById` and `loggedByName` from the active session actor.

### 2.2 How the Codebase Stays Scalable for Multi-User (Phase 2+)
To ensure adding staff profiles, PIN locks, and RBAC later requires **zero ViewModel or Repository rewrites**, enforce these four architectural boundaries from Day 1:

1. **`SessionContext` (Single Source of Identity & Scope)**
   - ViewModels and Repositories **never** read `Auth.auth().currentUser?.uid` directly.
   - Instead, they depend on `SessionContext` (injected via environment/DI container):
     ```swift
     struct BusinessScope: Equatable, Sendable {
         let businessId: String
     }

     enum OperatorRole: String, Codable, CaseIterable, Sendable {
         case owner = "Owner"
         case manager = "Manager"
         case cashier = "Cashier"
     }

     struct OperatorProfile: Identifiable, Codable, Equatable, Sendable {
         let id: String          // e.g. "owner" or "staff_<timestamp>"
         var fullName: String
         var role: OperatorRole
         var avatarUrl: String?
     }

     @Observable
     final class SessionContext {
         private(set) var scope: BusinessScope?
         private(set) var activeOperator: OperatorProfile?
         private(set) var businessProfile: BusinessProfile?
         var isAuthenticated: Bool { scope != nil && activeOperator != nil }
     }
     ```
   - *Future multi-user upgrade:* Populate `activeOperator` from a `ProfileSwitcherView` instead of auto-loading `"owner"`. No repository or feature ViewModel changes.

2. **`FirestorePathBuilder` (Tenant-Scoped Data Access)**
   - Centralize all Firestore/Storage paths using `scope.businessId` rather than `Auth.uid`:
     - `businesses/{businessId}/products`
     - `businesses/{businessId}/settings/products`
     - `businesses/{businessId}/orders`
     - `businesses/{businessId}/ledger`
     - `businesses/{businessId}/customers`
     - `businesses/{businessId}/discounts`
     - Storage: `business/{businessId}/products/{productId}/image.jpg`, `business/{businessId}/transactions/{entryId}/receipt.jpg`

3. **`FeatureAccessPolicy` Protocol (Centralized Authorization Seam)**
   - Define every feature capability in a protocol checked by `AppRouter` / `RootShellView`:
     ```swift
     enum AppFeature: String, CaseIterable, Hashable {
         case dashboard, finance, sales, products, businessSettings
     }

     protocol FeatureAccessPolicy: Sendable {
         func canAccess(_ feature: AppFeature) -> Bool
         var defaultLandingFeature: AppFeature { get }
     }

     // Phase 1 (Single-User): Full access to everything
     struct UnrestrictedAccessPolicy: FeatureAccessPolicy {
         func canAccess(_ feature: AppFeature) -> Bool { true }
         var defaultLandingFeature: AppFeature { .dashboard }
     }
     ```
   - *Future multi-user upgrade:* Swap in `RoleBasedAccessPolicy(role: operator.role)` at the DI container level (`Owner`: all; `Manager`: dashboard, finance, products; `Cashier`: sales, products).

4. **Repository Protocol Abstraction**
   - Every Firestore store becomes a `protocol` + `Firestore...Repository` implementation, allowing SwiftUI Previews and unit tests to inject `Mock...Repository` without hitting Firebase.

---

## 3. Recommended Xcode Project & Folder Structure (MVVM)

```text
MicroOps/
├── App/
│   ├── MicroOpsApp.swift              # FirebaseApp.configure(), DI container setup
│   ├── AppContainer.swift             # Dependency factory (repositories, SessionContext, policy)
│   └── RootView.swift                 # Auth -> Onboarding -> MainShellView state machine
│
├── Core/
│   ├── Session/
│   │   ├── SessionContext.swift
│   │   ├── FeatureAccessPolicy.swift
│   │   └── AuthService.swift          # FirebaseAuth wrapper + auto-load owner profile
│   ├── Firebase/
│   │   ├── FirestorePathBuilder.swift
│   │   └── StorageService.swift       # JPEG compression + FirebaseStorage upload/URL
│   ├── Formatting/
│   │   ├── CurrencyFormatter.swift    # Hardcoded IDR ("Rp 150.000")
│   │   └── DateFormatting.swift
│   ├── PDF/
│   │   ├── FinancialReportPDFBuilder.swift
│   │   └── ReceiptPDFBuilder.swift
│   └── DesignSystem/
│       ├── Theme.swift                # Brand colors (#004D40, #4DB6AC, #F8F7F4), badges
│       └── ToastBanner.swift          # Equivalent to ToastContainer.vue / useToastStore
│
├── Domain/
│   ├── Models/
│   │   ├── BusinessProfile.swift
│   │   ├── Product.swift              # Rental item model + ProductCategorySettings
│   │   ├── Order.swift                # Rental Order, OrderItem, OrderStatus, PaymentStatus, PaymentMethod
│   │   ├── LedgerEntry.swift          # Manual + auto-derived Sale income, ExpenseGroup
│   │   ├── Customer.swift             # Lightweight supporting model for POS selection
│   │   └── Discount.swift             # Lightweight supporting model for POS calculations
│   └── Repositories/
│       ├── BusinessRepository.swift
│       ├── ProductRepository.swift
│       ├── OrderRepository.swift
│       ├── FinanceRepository.swift
│       └── SupportingPOSRepository.swift # Read-only stream for customers & active discounts
│
├── Features/
│   ├── Auth/
│   │   ├── AuthViewModel.swift
│   │   ├── LoginView.swift
│   │   ├── SignupView.swift
│   │   └── OnboardingView.swift
│   │
│   ├── Shell/
│   │   ├── MainShellView.swift        # TabView (iPhone) / NavigationSplitView (iPad/Mac)
│   │   └── BusinessSettingsSheet.swift # Minimal settings (biz info, logo, QRIS QR, sign out)
│   │
│   ├── Dashboard/                     # [Sidebar Feature 1]
│   │   ├── DashboardViewModel.swift
│   │   ├── DashboardView.swift
│   │   └── Components/
│   │       ├── KPICardView.swift
│   │       ├── RevenueVsExpensesChart.swift
│   │       ├── DailySalesTrendChart.swift
│   │       ├── TopProductsDonutChart.swift
│   │       └── OrderStatusDonutChart.swift
│   │
│   ├── Finance/                       # [Sidebar Feature 2]
│   │   ├── FinanceViewModel.swift
│   │   ├── FinanceView.swift
│   │   └── Components/
│   │       ├── FinanceSummaryCards.swift
│   │       ├── ExpenseBreakdownGrid.swift
│   │       ├── LedgerEntryRow.swift
│   │       ├── AddLedgerEntrySheet.swift
│   │       ├── LedgerEntryDetailSheet.swift
│   │       ├── AllLedgerEntriesSheet.swift
│   │       └── ExportReportSheet.swift
│   │
│   ├── Sales/                         # [Sidebar Feature 3]
│   │   ├── SalesViewModel.swift
│   │   ├── NewOrderViewModel.swift
│   │   ├── SalesView.swift
│   │   └── Components/
│   │       ├── OrderRowView.swift
│   │       ├── NewOrderPOSView.swift  # Step 1: Rental Catalog + Cart + Payment Method + Discount/Partial
│   │       ├── AwaitingPaymentView.swift # Step 2: QRIS QR / Card Terminal prompt
│   │       ├── OrderReceiptView.swift # Step 3 / View Receipt + PDF + ShareLink
│   │       ├── AllOrdersSheet.swift
│   │       └── CollectFinalPaymentSheet.swift
│   │
│   └── Products/                      # [Sidebar Feature 4]
│       ├── ProductsViewModel.swift
│       ├── ProductFormViewModel.swift
│       ├── ProductsView.swift
│       └── Components/
│           ├── ProductRowView.swift
│           ├── AllProductsSheet.swift
│           ├── ProductFormView.swift  # Full-screen Add / Edit Rental item (matches ProductFormScreen.vue)
│           └── CategoryChipEditor.swift
```

---

## 4. Domain Models & Firestore Schema Mapping

Exact field parity with the Vue app ensures both platforms can share the same Firebase project safely, while scoping the SwiftUI UI and business logic to **Rentals only**.

### 4.1 `Product` (`businesses/{bizId}/products/{id}`)
| Swift Property | Firestore Key | Type | Notes |
| :--- | :--- | :--- | :--- |
| `id` | `@DocumentID` | `String?` | Firestore document ID |
| `name` | `name` | `String` | Required |
| `sku` | `sku` | `String` | Optional, uppercased in UI |
| `price` | `price` | `Double` | Rental base rate |
| `type` | `type` | `String` | Always written as `"Rental"`. Repository filters incoming items to `type == "Rental"` so any legacy `"Service"` docs in Firestore are ignored |
| `category` | `category` | `String` | Default `"General"` |
| `customStatus` | `customStatus` | `String?` | Optional warning tag (e.g. `"Under Repair"`) |
| `imageUrl` | `imageUrl` | `String?` | Storage URL (`business/{bizId}/products/{id}/image.jpg`) |
| `rateUnit` | `rateUnit` | `RateUnit` | `"hour"` \| `"day"` (Sales POS also converts to `"month"`) |
| `maxDuration` | `maxDuration` | `Int?` | Max rental duration |
| `stock` | `stock` | `Int` | Rental units available (default `0`) |
| `rentalStatus` | `rentalStatus` | `RentalStatus` | `"Available"` \| `"Rented"` (defaults to `"Available"`) |
| `createdAt` / `updatedAt` | `createdAt` / `updatedAt` | `Date?` | Server timestamps |

> **Excluded Service fields:** `serviceDuration`, `serviceDurationUnit`, and `defaultNotes` are omitted from the SwiftUI domain model and form.
>
> **Category settings doc:** `businesses/{bizId}/settings/products` -> `categories: [String]` (default `["General", "Equipment"]` if missing, while preserving any existing custom categories in Firestore).

### 4.2 `Order` & `OrderItem` (`businesses/{bizId}/orders/{id}`)
- **`Order` fields:** `orderNumber` (`"#<5 digits>"`), `customerName` (default `"Walk-in Customer"`), `customerId`, `items: [OrderItem]`, `subtotal` (`subtotalRaw`), `lineDiscountsTotal`, `discountId`, `discountName`, `discountType`, `discountValue`, `discountAmount`, `total`, `paidAmount`, `remainingAmount`, `status` (`Active`, `Return Due`, `Completed`, plus read-only decode fallback for `Processing`/`Cancelled`), `hasRentals` (always `true` for newly created orders), `paymentMethod` (`Cash`, `QRIS`, `Card`), `finalPaymentMethod`, `paymentStatus` (`Paid`, `Partial`), `partialPercent`, `createdAt`, `updatedAt`, `completedAt`, `settledAt`.
- **`OrderItem` fields:** `productId`, `name`, `sku`, `qty` (always `1` per rental line), `price` (effective rate for chosen billing unit), `rawSubtotal`, `lineDiscountAmount`, `subtotal`, `productDiscount` (`name`, `amount`), `isRental` (`true`), `rateUnit` (`"hour"` | `"day"` | `"month"`), `duration` (`Int`), `rentalStartAt` (`Date`), `rentalEndAt` (`Date`).
- **Excluded Service fields:** `hasServices`, `serviceNotes`, `completionNote`, `isService`, `scheduledAt`, `estimatedDuration`.

### 4.3 `LedgerEntry` (`businesses/{bizId}/ledger/{id}`)
- **Manual entry fields:** `type` (`"income"` \| `"expense"`), `category`, `remarks`, `amount: Double`, `date` (`"YYYY-MM-DD"`), `receiptUrl`, `loggedByName`, `loggedById`, `createdAt`.
- **Auto-derived Sales Income (in-memory only, read-only):** Mapped from `orders` where `paymentStatus == "Paid"`:
  - `id = "sale-\(order.id)"`, `type = .income`, `category = "Rental Sales"` (or `"Product Sales"` for web parity), `remarks = "\(order.orderNumber) · \(order.customerName)"`, `amount = order.total`, `origin = .sale`, `isReadOnly = true`.

---

## 5. Detailed Migration Plan by Module (The 4 Sidebar Features)

### Shell & Navigation Mapping
- **Web (`Sidebar.vue`):** 4 active items (`Dashboard`, `Finance`, `Sales & Orders`, `Products`) + bottom Profile/Logout + floating `Header.vue` (Dark Mode & Business Settings).
- **SwiftUI (`MainShellView`):**
  - **Compact width (iPhone):** `TabView` with the 4 tabs + a toolbar profile/settings button opening `BusinessSettingsSheet`.
  - **Regular width (iPad / macOS):** `NavigationSplitView` sidebar listing the exact 4 `AppFeature` destinations + bottom account/settings controls, matching the web layout.
  - **Toast feedback:** Overlay `ToastBanner` driven by an `@Observable ToastManager` (`.loading`, `.success`, `.error`, auto-dismissing after 3.5s / 5s).

---

### Feature 1: Dashboard (`src/modules/dashboard/`)
**Web sources:** `Dashboard.vue`, `useDashboardAnalytics.js`

#### ViewModel (`DashboardViewModel`)
- **Dependencies:** `OrderRepository` (live stream), `FinanceRepository` (live stream).
- **KPIs (computed reactively):**
  1. **Total Revenue:** Sum of `order.total` for all orders where `paymentStatus == .paid`.
  2. **Net Profit:** `financeTotalIncome - financeTotalExpenses` (where `financeTotalIncome` includes paid rental orders + manual ledger income).
  3. **Total Orders:** Count of all orders.
  - *Note:* `CurrencyFormatter.compact(value)` formats `>= 1,000,000` as `Rp X.XM`, `>= 1,000` as `Rp X.XK`, matching `Dashboard.vue`.
- **Chart Datasets (computed):**
  1. **Revenue vs Expenses (Last 6 Months):** Array of last 6 calendar months (`label`, `revenue` from paid orders, `expenses` from ledger expenses).
  2. **Daily Sales Trend (Last 14 Days):** 14 daily buckets summing `order.total` for paid orders.
  3. **Top 5 Rental Items by Revenue:** Aggregate item `subtotal` (fallback `price * qty`) across paid orders, sort descending, take top 5.
  4. **Order Status Distribution:** Counts for `["Paid", "Active", "Return Due", "Cancelled"]` matching `(order.paymentStatus == status) || (order.status == status)` (or `["Paid", "Processing", "Active", "Cancelled"]` if strict parity with legacy web orders is needed).

#### SwiftUI Views (`Swift Charts`)
- **KPI Grid:** 3-column (`LazyVGrid` adaptive) cards (`Total Revenue`, `Net Profit` turning red when negative, `Total Orders`).
- **Chart 1:** Grouped `BarMark` (`Revenue` in emerald `#059669`, `Expenses` in red `#EF4444`).
- **Chart 2:** `LineMark` + `AreaMark` with Catmull-Rom interpolation (`.interpolationMethod(.catmullRom)`) in teal `#0D9488`.
- **Chart 3 & Chart 4:** `SectorMark` donut charts (`innerRadius: .ratio(0.65)`) with custom bottom legends. (Use `@Environment(\.colorScheme)` automatically instead of JS `MutationObserver` for dark mode).

---

### Feature 2: Finance (`src/modules/finance/`)
**Web sources:** `Finance.vue`, `finance.js`

#### ViewModel (`FinanceViewModel`)
- **Dependencies:** `FinanceRepository`, `OrderRepository`, `StorageService`, `SessionContext`.
- **Category Lists:**
  - Income: `["Rental Income", "Investment Returns", "Refunds Received", "Other Income"]` (+ custom `+ Add New Category`).
  - Expenses: `["Bills & Utilities", "Rent / Mortgage", "Salaries", "Marketing", "Equipment", "Maintenance", "Transport", "Insurance", "Other Expenses"]` (+ custom).
- **Merged State:**
  - `allIncome`: `[salesIncome, manualIncome]` sorted descending by `createdAt ?? parsed(date)`.
  - `allExpenses`: `manualExpenses` sorted descending.
  - `totalIncome`, `totalExpenses`, `totalBalance = totalIncome - totalExpenses`.
- **Expense Grouping:**
  - `Cost of Goods`: `["Procurement"]` (orange)
  - `Overhead`: `["Rent / Mortgage", "Salaries", "Insurance"]` (red)
  - `Operations`: `["Bills & Utilities", "Marketing", "Maintenance", "Transport"]` (amber)
  - `Other`: fallback for any custom category (gray)
- **Table & Filter State:**
  - Latest 15 entries shown on main Income & Expenses sections.
  - Interactive `expenseGroupFilter` chip bar + clickable `ExpenseBreakdownGrid` cards.
  - `View All` sheet with search (`category` / `remarks`) + dynamic category filter chips.
- **CRUD & Receipt Upload:**
  - `addEntry(type, category, customCategory, remarks, amount, date, receiptImageData)`:
    - Writes to `businesses/{bizId}/ledger` with `loggedById` and `loggedByName` from `SessionContext`.
    - If receipt photo selected (via `PhotosPicker`), compresses to JPEG (max 1200px, quality 0.85), uploads to `business/{bizId}/transactions/{docId}/receipt.jpg`, and updates `receiptUrl`.
  - `deleteEntry(entry)`: Blocked if `entry.isReadOnly` (`origin == .sale`); deletes manual entries from Firestore.
- **PDF Report Export (`FinancialReportPDFBuilder`):**
  - Date range picker (`from` defaults to 1st of current month, `to` defaults to today).
  - Generates A4 PDF via `UIGraphicsPDFRenderer`: Header (`Financial Report`, business name, date range), Summary table (`Net Balance`, `Total Income`, `Total Expenses`), Expense Breakdown by group, Income Entries table, Expense Entries table, and page footer (`Generated by MicroOps · Page X of Y`). Presents `ShareLink` / `UIActivityViewController`.

---

### Feature 3: Sales & Orders (`src/modules/sales/`)
**Web sources:** `Sales.vue`, `sales.js`

> **Important cross-module note:** Even though `Customers` and `Discounts` tabs are hidden from the sidebar, `Sales.vue` consumes `customers` and `discounts` collections for POS selection, exclusive customer discounts, item-level discounts, and partial-payment eligibility. Include a lightweight read-only `SupportingPOSRepository` (streaming `businesses/{bizId}/customers` and `businesses/{bizId}/discounts`) so existing Firestore POS rules work identically, with graceful fallback to `"Walk-in Customer"` and `0` discounts when empty.

#### ViewModels (`SalesViewModel` & `NewOrderViewModel`)
- **`SalesViewModel` (Rental Orders List & Lifecycle):**
  - Streams `orders` sorted descending by `updatedAt ?? createdAt`; shows latest 15 on main screen + `AllOrdersSheet` with search (`orderNumber`, `customerName`).
  - **Live Rental Countdown Timer:** `TimelineView(.periodic(from: .now, by: 1))` or 1-second `Timer` in `SalesViewModel`. For every `Active` rental order, checks `rentalEndAt`:
    - Displays `Xh Ym Zs` (or `Ym Zs`).
    - When `<= 0` (and not already in `completingOrderIds`), automatically calls `completeRentalOrder`:
      - Sets order `status` to `"Return Due"` if `paymentStatus == .partial`, else `"Completed"` (with `completedAt`).
      - Resets each rental item's product `rentalStatus` back to `"Available"`.
  - **Collect Final Payment (`Return Due` orders):** Opens `CollectFinalPaymentSheet` showing Total, Deposit Paid, Balance Due, payment method (`Cash`, `QRIS`, `Card`) + Business QRIS QR image if `QRIS` selected; confirms -> sets `status = "Completed"`, `paymentStatus = "Paid"`, `remainingAmount = 0`, `finalPaymentMethod`, `completedAt`.
  - **Settle Partial Balance (any remaining `Partial` order):** Sets `paymentStatus = "Paid"`, `remainingAmount = 0`, `settledAt`.
- **`NewOrderViewModel` (3-Step Rental POS Flow):**
  - **Step 1 — Rental Catalog & Cart:**
    - Optional customer picker (`Walk-in Customer` or existing customer).
    - **No product-type tabs needed** (all items are Rentals); keep dynamic Category chips (from `settings/products` filtered to categories currently used by rental products).
    - **Rental Cart Rules:**
      - If `product.rentalStatus == "Rented"`, card shows `"Currently Rented"` and reservation is disabled.
      - Otherwise toggle `Reserve` / `✓ Reserved` (`qty = 1`).
      - Billing unit segmented control (`Hr`, `Day`, `Mo` -> `hour`, `day`, `month`).
      - Duration stepper/input (`1...(product.maxDuration ?? 999)`).
      - Rate conversion (`getEffectiveRate`): `hour->day = *24`, `hour->month = *24*30`, `day->month = *30`.
    - **Discounts:** Auto-applies `productDiscountMap[productId]` per line item; if a registered customer is selected, unlocks Order Discount picker (order-level discounts where `productId == nil` and `customerId == nil || customerId == selectedCustomerId`).
    - **Partial Payment:** Unlocked when `selectedCustomerId != nil` (since every cart item is a rental); slider `10%...90%` step `5%` (default `50%`).
    - **Item Status Warnings:** Displays amber warning banner if any reserved item has non-empty `customStatus`.
    - **Checkout Action:** `Cash` submits order immediately and jumps to **Step 3**; `QRIS` or `Card` advances to **Step 2**.
  - **Step 2 — Awaiting Payment (`QRIS` / `Card`):**
    - `QRIS`: Renders `businesses/{bizId}.qrisQrUrl` (via `AsyncImage`) and `accountName`.
    - `Card`: Terminal tap/insert prompt.
    - `Payment Received` button calls `createOrder` (`status: "Active"`, `hasRentals: true`, computes `rentalStartAt` & `rentalEndAt` using `hour: 3600s`, `day: 86400s`, `month: 30 * 86400s`), updates each reserved product to `rentalStatus = "Rented"`, and transitions to **Step 3**.
  - **Step 3 — Receipt (`OrderReceiptView`):**
    - Styled thermal-receipt card (teal `#004D40` header, PAID/PARTIAL pill, scalloped/dashed divider, rental line items showing `duration rateUnit(s) × price/rateUnit`, item/order discounts, `Total`, `Paid Now`, and `Balance Due` banner if partial).
    - **Export PDF (`ReceiptPDFBuilder`):** 80mm-equivalent receipt PDF + **Share (`ShareLink`)** using native iOS share sheet.

---

### Feature 4: Products (`src/modules/products/`)
**Web sources:** `Products.vue`, `ProductFormScreen.vue`, `products.js`, `useProductCategories.js`

#### ViewModels (`ProductsViewModel` & `ProductFormViewModel`)
- **`ProductsViewModel` (Rental Catalog List):**
  - Streams `businesses/{bizId}/products` filtered to `type == "Rental"`, sorted descending by `updatedAt ?? createdAt`.
  - Shows latest 15 on main screen + `AllProductsSheet` for full list.
  - Displays thumbnail (`AsyncImage` or colored 2-letter initials fallback), name, SKU, category badge, `customStatus` warning pill, rate (`/ rateUnit`), and availability badge (`Available` in green / `Rented` in amber).
- **`ProductFormViewModel` (Full-Screen Add & Edit Rental Item):**
  - Mirrors `ProductFormScreen.vue` with pinned bottom CTA (`Save item` / `Save changes`) and floating close button, **dedicated exclusively to Rentals** (no `Service` vs `Rental` type switcher).
  - **Photo Picker (`PhotosPicker`):** Compresses image to JPEG (`maxWidth = 800`, `quality = 0.85`), uploads to `business/{bizId}/products/{productId}/image.jpg`, updates `imageUrl`. Supports removing existing image.
  - **Category Manager:** Interactive chip selector + inline `+ Add` / `×` delete synced to `businesses/{bizId}/settings/products`.
  - **Rental Fields:**
    - `name` (required)
    - `price` — labeled `Rate (Rp)` (required)
    - `sku` (optional, uppercased)
    - `customStatus` (optional warning note, e.g. `"Under Repair"`)
    - `rateUnit` (`Per hour` / `Per day`)
    - `maxDuration` (`Max duration (hrs / days)`)
    - `stock` (`Units available`)
  - **Create Behavior:** Automatically sets `type = "Rental"` and `rentalStatus = "Available"`.
  - **Delete Item (Edit mode):** Confirmation alert -> deletes Firestore document.

---

## 6. Supporting Auth, Onboarding & Minimal Settings (Single-User)

Even though the focus is the 4 sidebar features, the app needs a clean entry path to obtain `businessId` and business metadata:
1. **`LoginView` & `SignupView`:**
   - Standard Firebase Email/Password sign-in and sign-up (no PIN field required in `SignupView` UI; writes `businesses/{uid}` and `businesses/{uid}/profiles/owner` in background).
   - On launch/login, `AuthService` listens to `Auth.auth().addStateDidChangeListener`, fetches `businesses/{uid}` + `profiles/owner` (falling back to a synthesized `Owner` profile if `profiles/owner` doesn't exist), and populates `SessionContext`.
2. **`OnboardingView`:**
   - Shown only when `businessProfile.onboardingCompleted == false`.
   - Collects `Business Name` (required), `Address`, `Phone`, `Website`; saves `businessTypes: ["rental"]`, `currency: "IDR"`, `onboardingCompleted: true`.
3. **`BusinessSettingsSheet` (Accessible from Shell Header):**
   - Allows editing business name, address, phone, website, logo, QRIS QR image & account details (since `Sales` Step 2 and `Finance` PDF report read these), appearance preference (System/Light/Dark), and Sign Out.
   - *Explicitly excluded in Phase 1:* Staff management CRUD (`addStaff`, `deleteStaff`) and `SelectProfileView`.

---

## 7. Phased Execution Roadmap

### Phase 1: Project Foundation & Core Infrastructure
- Initialize Xcode project (iOS 17.0+ deployment target) with SPM dependencies: `FirebaseAuth`, `FirebaseFirestore`, `FirebaseStorage`.
- Implement `Theme`, `CurrencyFormatter` (IDR), `DateFormatting`, `ToastManager`, `FirestorePathBuilder`, `StorageService` (JPEG resizing/compression).
- Implement `SessionContext`, `FeatureAccessPolicy` (`UnrestrictedAccessPolicy`), and `AuthService` + `LoginView` / `SignupView` / `OnboardingView`.

### Phase 2: Domain Models & Firestore Repositories
- Implement `Codable` models (`BusinessProfile`, `Product` [Rental], `Order`, `OrderItem`, `LedgerEntry`, `Customer`, `Discount`) with unit tests verifying Firestore serialization/deserialization against real web documents (including gracefully ignoring/decoding any legacy `Service` records).
- Implement `AsyncStream`-based repositories (`ProductRepository`, `OrderRepository`, `FinanceRepository`, `BusinessRepository`, `SupportingPOSRepository`) with mock implementations for SwiftUI Previews.

### Phase 3: Feature Implementation (Ordered by Dependency)
1. **Products** (`ProductsView`, `AllProductsSheet`, `ProductFormView` for Rentals + photo upload + category settings).
2. **Sales & Orders** (`SalesView`, `NewOrderPOSView`, `AwaitingPaymentView`, `OrderReceiptView`, `ReceiptPDFBuilder`, live rental countdown, `CollectFinalPaymentSheet`).
3. **Finance** (`FinanceView`, `ExpenseBreakdownGrid`, `AddLedgerEntrySheet`, `LedgerEntryDetailSheet`, `AllLedgerEntriesSheet`, `FinancialReportPDFBuilder`).
4. **Dashboard** (`DashboardView`, KPI cards, 4 Swift Charts views reading live `OrderRepository` + `FinanceRepository` streams).

### Phase 4: Polish, Parity Verification & Testing
- Unit tests for `NewOrderViewModel` (rental rate conversions, line/order discounts, partial deposit math, `rentalEndAt` calculation), `FinanceViewModel` (sale auto-income merge, expense grouping), and `DashboardViewModel` (6-month & 14-day bucket alignment).
- Verify Dark Mode across all charts, cards, and modals; verify iPhone (`TabView`) and iPad (`NavigationSplitView`) responsive layouts.
- Cross-check live writes from iOS against the existing Vue web app on the same Firebase project.

---

## 8. Key Risks & Parity Pitfalls to Watch
1. **Legacy `Service` Documents in Existing Firestore:** If the shared Firebase project already contains `Service` products or `Scheduled`/`In Progress` service orders from the web app, `ProductRepository` should filter `type == "Rental"` on read, while `Order` decoding should allow unknown/legacy status strings gracefully so existing orders don't crash decoding (and still contribute accurately to Dashboard/Finance totals).
2. **Rental `stock` vs `rentalStatus`:** In `Sales.vue`, `toggleRental` treats rentals as a single-unit toggle gated by `rentalStatus == "Rented"`, even though `ProductFormScreen.vue` has a `stock` ("Units available") field. Keep the exact web behavior (`rentalStatus` toggle) in Phase 1 so web and iOS stay consistent.
3. **Rental `month` Billing Unit:** `ProductFormScreen.vue` only lets the user configure `rateUnit` as `hour` or `day`, while `Sales.vue` allows selecting `hour`, `day`, or `month` at checkout and converts rates (`* 24`, `* 30`, `* 720`). Replicate `getEffectiveRate` in `NewOrderViewModel` verbatim.
4. **Order `status` vs `paymentStatus` in Dashboard Chart 4:** `useDashboardAnalytics.js` counts an order under `['Paid', 'Processing', 'Active', 'Cancelled']` if **either** `order.paymentStatus == s` **or** `order.status == s`. For a rental-only app, decide whether to keep `'Return Due'` instead of `'Processing'` in Chart 4.
5. **Firestore Legacy QR Keys:** Read `qrisQrUrl` with fallback to `duitnowQrUrl`, and `qrisId` with fallback to `duitnowId`, matching `Sales.vue` and `BusinessProfile.vue`.
6. **Currency Rounding:** `useCurrency.js` formats `Rp` with `Math.round` and `id-ID` thousand separators (`.` in Indonesian locale). Use `Locale(identifier: "id_ID")` with `maximumFractionDigits = 0` in `CurrencyFormatter`.
