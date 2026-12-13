# MicroOps — SwiftUI (MVVM) Migration Plan

**Target Platform:** iOS 17.0+ / iPadOS 17.0+ (adaptive `NavigationSplitView` + compact iPhone navigation)  
**Architecture:** MVVM with Swift Observation (`@Observable`), `@MainActor` ViewModels, Protocol-Oriented Services/Repositories, and Async/Await + `AsyncStream`  
**Backend Compatibility:** 100% schema-compatible with existing Firebase Auth, Cloud Firestore, and Firebase Storage used by the Vue 3 web client  

---

## 1. Executive Summary & Migration Goals

MicroOps is currently a Vue 3 + Vite + Pinia + VueFire single-page web application backed by Firebase (`firebase` v12.9.0). It serves rental and service micro-businesses with multi-profile PIN switching (`Owner`, `Manager`, `Cashier`, `Staff`), a POS checkout flow supporting rentals (countdown timers + partial deposits) and scheduled services, catalog management, customer & document management, product/order discounts, financial ledger tracking with PDF reports, and an analytics dashboard.

This document defines the exact, zero-guesswork blueprint to migrate MicroOps to native **SwiftUI** using **MVVM** while maintaining full data compatibility with the live Firebase backend so web and iOS clients can operate against the same `businesses/{businessId}` tenant data.

### Core Architectural Principles
1. **Strict MVVM Separation:**
   - **Model:** Pure `Codable`, `Identifiable`, `Hashable`, `Sendable` domain structs and enums. No SwiftUI or Firebase SDK types leak into UI components.
   - **Service / Repository:** Protocol-backed Firebase wrappers (`AuthServicing`, `Firestore` listeners via `AsyncStream`, `Storage` uploads, `UIGraphicsPDFRenderer` exports) injected into ViewModels for testability and SwiftUI Previews.
   - **ViewModel:** `@MainActor @Observable` classes holding presentation state, form validation, derived analytics/totals, and async actions.
   - **View:** Purely declarative SwiftUI views observing ViewModels, with zero direct Firestore/Storage calls.
2. **iOS 17+ Modern Swift Concurrency:** Use `@Observable` instead of `ObservableObject`/`@Published`, `.task` modifiers for lifecycle-scoped Firestore listeners, and structured concurrency (`TaskGroup` / `async let`) for parallel loads.
3. **Adaptive Layout:** iPad uses `NavigationSplitView` (matching the desktop sidebar in `Sidebar.vue`); iPhone uses `TabView` / `NavigationStack` with a profile/settings menu (matching `App.vue` mobile header).

---

## 2. Current Web Codebase Audit & 1:1 Migration Mapping

Every file in `src/` has been audited and mapped to its SwiftUI MVVM counterpart.

### 2.1 App Shell, Routing & Shared Infrastructure

| Current Web File | Current Responsibility | SwiftUI MVVM Target |
|---|---|---|
| `src/main.js` | Initializes Pinia, Router, VueFire | `App/MicroOpsApp.swift` (`FirebaseApp.configure()`, root `AppState` & `DependencyContainer`) |
| `src/App.vue` | Authenticated shell (sidebar, mobile top bar, dropdown, dark mode, toasts) | `App/RootShellView.swift` + `App/AppState.swift` |
| `src/app/router/index.js` | Auth/session/profile/onboarding/role route guards (`beforeEach`) | `App/AppState.swift` (`SessionPhase` enum) + `App/NavigationRouter.swift` |
| `src/shared/lib/firebaseClient.js` | Firebase app, Auth, Firestore, Storage initialization (`VITE_FIREBASE_*`) | `Core/Firebase/FirebaseManager.swift` + `GoogleService-Info.plist` |
| `src/shared/components/Sidebar.vue` | Role-filtered navigation drawer (`Dashboard`, `Finance`, `Sales & Orders`, `Products`, `Customers`, `User Profile`, `Logout`) | `Shared/Navigation/AppNavigationView.swift` |
| `src/shared/components/Header.vue` | Fetches `businesses/{bizId}` (`name`, `logoUrl`), dark mode toggle, profile switcher, Business Settings, Sign Out | `Shared/Navigation/AccountMenuView.swift` + `AppState` business metadata |
| `src/shared/stores/toast.js` & `ToastContainer.vue` | Global toast queue (`success` 3.5s, `error` 5s, `loading` persistent) | `Shared/Feedback/ToastManager.swift` + `ToastOverlayModifier.swift` |
| `src/shared/stores/currency.js` & `useCurrency.js` | Hardcoded IDR formatting (`Rp`, `id-ID` integer formatting) | `Core/Formatting/CurrencyFormatter.swift` |
| `src/shared/composables/useDarkMode.js` | Persisted light/dark mode (`localStorage` `'theme'`) | `Core/Theme/ThemeManager.swift` (`@AppStorage("theme")` + `.preferredColorScheme`) |
| `src/style.css` | Brand colors (`#004D40`, `#4DB6AC`, `#F8F7F4`), `Plus Jakarta Sans`, `.compact-text` scale | `Core/Theme/AppTheme.swift` (Color assets, typography tokens) |

### 2.2 Feature Modules

| Module | Current Web Files | SwiftUI MVVM Targets |
|---|---|---|
| **Auth & Profiles** | `src/modules/auth/stores/auth.js`<br>`src/modules/auth/composables/useAuth.js`<br>`src/modules/auth/views/Login.vue`<br>`src/modules/auth/views/Signup.vue`<br>`src/modules/auth/views/SelectProfile.vue`<br>`src/modules/auth/views/Profile.vue` | `Core/Models/UserProfile.swift`<br>`Features/Auth/Repositories/AuthRepository.swift`<br>`Features/Auth/ViewModels/LoginViewModel.swift`<br>`Features/Auth/ViewModels/SignupViewModel.swift`<br>`Features/Auth/ViewModels/SelectProfileViewModel.swift`<br>`Features/Profile/ViewModels/ProfileViewModel.swift`<br>`Features/Auth/Views/{LoginView,SignupView,SelectProfileView}.swift`<br>`Features/Profile/Views/ProfileView.swift` |
| **Onboarding** | `src/shared/views/Onboarding.vue` | `Features/Onboarding/ViewModels/OnboardingViewModel.swift`<br>`Features/Onboarding/Views/OnboardingView.swift` |
| **Dashboard** | `src/modules/dashboard/composables/useDashboardAnalytics.js`<br>`src/modules/dashboard/views/Dashboard.vue` | `Features/Dashboard/ViewModels/DashboardViewModel.swift`<br>`Features/Dashboard/Views/DashboardView.swift` (using Apple `Charts`) |
| **Products** | `src/modules/products/stores/products.js`<br>`src/modules/products/composables/useProductCategories.js`<br>`src/modules/products/views/Products.vue`<br>`src/modules/products/views/AddProduct.vue`<br>`src/modules/products/views/EditProduct.vue`<br>`src/modules/products/components/ProductFormScreen.vue` | `Core/Models/Product.swift`<br>`Features/Products/Repositories/ProductRepository.swift`<br>`Features/Products/ViewModels/ProductsListViewModel.swift`<br>`Features/Products/ViewModels/ProductFormViewModel.swift`<br>`Features/Products/Views/ProductsView.swift`<br>`Features/Products/Views/ProductFormView.swift` |
| **Sales & POS** | `src/modules/sales/stores/sales.js`<br>`src/modules/sales/views/Sales.vue` | `Core/Models/SalesOrder.swift`<br>`Features/Sales/Repositories/SalesRepository.swift`<br>`Features/Sales/ViewModels/SalesListViewModel.swift`<br>`Features/Sales/ViewModels/POSCheckoutViewModel.swift`<br>`Features/Sales/ViewModels/ReceiptViewModel.swift`<br>`Features/Sales/Views/{SalesView,POSCheckoutSheet,PaymentStepView,ReceiptView,CollectFinalPaymentSheet,CompleteServiceSheet}.swift`<br>`Core/PDF/ReceiptPDFGenerator.swift` |
| **Customers** | `src/modules/customer/stores/customers.js`<br>`src/modules/customer/views/Customer.vue`<br>`src/shared/components/CustomerDetailModal.vue` | `Core/Models/Customer.swift`<br>`Features/Customers/Repositories/CustomerRepository.swift`<br>`Features/Customers/ViewModels/CustomersViewModel.swift`<br>`Features/Customers/ViewModels/CustomerDetailViewModel.swift`<br>`Features/Customers/Views/{CustomersView,AddCustomerSheet,CustomerDetailSheet}.swift` |
| **Discounts** | `src/modules/customer/stores/discounts.js`<br>`src/modules/customer/views/Discounts.vue` | `Core/Models/Discount.swift`<br>`Features/Discounts/Repositories/DiscountRepository.swift`<br>`Features/Discounts/ViewModels/DiscountsViewModel.swift`<br>`Features/Discounts/Views/{DiscountsView,DiscountFormSheet}.swift` |
| **Finance** | `src/modules/finance/stores/finance.js`<br>`src/modules/finance/views/Finance.vue` | `Core/Models/LedgerEntry.swift`<br>`Features/Finance/Repositories/FinanceRepository.swift`<br>`Features/Finance/ViewModels/FinanceViewModel.swift`<br>`Features/Finance/Views/{FinanceView,LedgerEntryFormSheet,LedgerEntryDetailSheet,FinanceExportSheet}.swift`<br>`Core/PDF/FinanceReportPDFGenerator.swift` |
| **Business Settings** | `src/modules/business/views/BusinessProfile.vue` | `Core/Models/Business.swift`<br>`Features/Business/Repositories/BusinessRepository.swift`<br>`Features/Business/ViewModels/BusinessSettingsViewModel.swift`<br>`Features/Business/Views/{BusinessSettingsView,AddStaffSheet}.swift` |
| **Access Gates** | `src/shared/views/AccessDenied.vue`<br>`src/shared/views/FeatureLocked.vue` | `Shared/Views/AccessDeniedView.swift` (and optional `FeatureLockedView.swift`) |

### 2.3 Unused / Commented / Legacy Web Items (Explicitly Classified)
Do **not** blindly port dead code; classify each explicitly:
1. **`src/modules/business/views/UserBusiness.vue`:** Not imported in `src/app/router/index.js`; contains static mock data (`MicroOps Enterprises`, `Java Coffee Co.`, `TechFlow Solutions`). **Do not migrate** in MVP (only revisit if multi-business switching is ever added to the backend).
2. **`useAuth.js` → `fetchProfile`:** Reads `doc(db, 'profiles', firebaseUser.uid)` and is an unexported legacy helper left over from pre-subcollection profiles. **Do not migrate**.
3. **`src/shared/stores/chat.js` & `src/shared/components/ChatPanel.vue`:** Fully implemented (`businesses/{bizId}/chat`), but the toggle buttons in `App.vue` (lines 88–97) and `Header.vue` (lines 81–90) are currently commented out. **Defer to Phase 7 (optional parity)** behind a feature flag.
4. **Discounts in `Sidebar.vue`:** `/discounts` is an active, working route in `src/app/router/index.js` (roles: `Owner`, `Manager`, `Cashier`), while its entry in `Sidebar.vue` (line 25) is currently commented out. Note: `Customers` has a stale comment `// Hidden from sidebar` above line 24, but `Customers` **is** active in the sidebar. In SwiftUI, expose `Discounts` cleanly (e.g., from Business/Sales/More menu or sidebar section) so discount CRUD remains reachable.
5. **Finance `originLabel` `'stock_in'` & Dashboard `openOrders`/`weeklyOrdersData`:** Legacy compatibility code from a removed inventory module (`// CHART 5: removed (inventory deleted)` in `useDashboardAnalytics.js`). Keep defensive decoding for `'stock_in'` in Finance if historical docs exist, but do not build inventory UI.

---

## 3. Exact Firebase Data Contract & Compatibility Rules

Because the iOS app shares the live Firebase project with the web app, **every collection path, Storage path, field name, and date encoding must match verbatim**.

### 3.1 Critical Path Distinction: `businesses` vs `business`
- **Cloud Firestore** uses **plural `businesses`**:
  - `businesses/{bizId}`
  - `businesses/{bizId}/profiles/{profileId}`
  - `businesses/{bizId}/products/{productId}`
  - `businesses/{bizId}/settings/products`
  - `businesses/{bizId}/customers/{customerId}`
  - `businesses/{bizId}/discounts/{discountId}`
  - `businesses/{bizId}/orders/{orderId}`
  - `businesses/{bizId}/ledger/{entryId}`
  - `businesses/{bizId}/chat/{messageId}`
- **Firebase Storage** uses **singular `business`** (hardcoded in `products.js`, `Profile.vue`, `BusinessProfile.vue`, `CustomerDetailModal.vue`, `Customer.vue`, `Finance.vue`):
  - Business logo: `business/{bizId}/profile/avatar.jpg`
  - QRIS QR image: `business/{bizId}/profile/qris_qr.jpg`
  - Staff/Owner avatar: `business/{bizId}/users/{profileId}/avatar.jpg`
  - Product photo: `business/{bizId}/products/{productId}/image.jpg`
  - Customer document: `business/{bizId}/customers/{customerId}/{epochMs}_{sanitizedFileName}`
  - Ledger receipt: `business/{bizId}/transactions/{entryId}/receipt.jpg`

> **Rule:** Never normalize `business/` to `businesses/` in Storage paths unless migrating existing Storage files and web code simultaneously.

### 3.2 Firestore Document Schemas & Type Quirks

#### 1. `businesses/{bizId}` (where `bizId == FirebaseAuth.currentUser.uid`)
| Field | Type | Notes |
|---|---|---|
| `owner_email` | `String` | Written on signup |
| `created_at` | `String` (ISO 8601) | Written as `new Date().toISOString()` on signup |
| `onboardingCompleted` | `Bool` | Defaults `false` on signup, `true` after onboarding (`?? true` fallback in `SelectProfile.vue`) |
| `businessTypes` | `[String]` | Hardcoded `["service", "rental"]` |
| `currency` | `String` | Hardcoded `"IDR"` |
| `name` | `String` | Business display name |
| `address` | `String` | Business address |
| `phone` | `String` | Business phone |
| `website` | `String` | Business website |
| `bankName` | `String` | Bank name |
| `accountNumber` | `String` | Bank account number |
| `accountName` | `String` | Account holder name (also shown under QRIS in POS Step 2) |
| `qrisId` | `String` | Read with fallback `data.qrisId ?? data.duitnowId` |
| `logoUrl` | `String` | Storage download URL |
| `qrisQrUrl` | `String` | Storage download URL; read with fallback `data.qrisQrUrl ?? data.duitnowQrUrl` |

#### 2. `businesses/{bizId}/profiles/{profileId}`
- Document IDs: `"owner"` for the initial owner; `"staff_{epochMs}"` for created staff.
- Fields: `full_name: String`, `role: String` (`"Owner" | "Manager" | "Cashier" | "Staff"`), `pin: String` (4 digits), `avatarUrl: String?`, `created_at: String` (ISO 8601).
- Note: `Staff` exists in `Profile.vue`'s `<select>` dropdown, while `BusinessProfile.vue` staff creation offers `["Owner", "Manager", "Cashier"]`. Decode `UserRole` cleanly supporting all 4 cases plus an `.unknown(String)` fallback.

#### 3. `businesses/{bizId}/products/{productId}`
- Fields: `name: String`, `sku: String?`, `price: Double`, `type: String` (`"Service" | "Rental"`), `category: String`, `rateUnit: String?` (`"hour" | "day"`), `maxDuration: Int?` (or numeric/empty string in web — decode flexibly!), `serviceDuration: Double?` (or numeric/empty string in web), `serviceDurationUnit: String?` (`"hour" | "day"`), `defaultNotes: String?`, `customStatus: String?`, `stock: Int`, `rentalStatus: String?` (`"Available" | "Rented"`), `imageUrl: String?`, `createdAt: Timestamp?`, `updatedAt: Timestamp?`.
- **Quirk to handle in Swift `Codable`:** In `ProductFormScreen.vue`, `maxDuration`, `serviceDuration`, and `stock` start as `""` (empty string) in `emptyForm()`, and `maxDuration`/`serviceDuration` are spread into Firestore without casting to `Number`! Therefore, in Swift, write a custom `FlexibleInt` / `FlexibleDouble` decoder (accepting `Int`, `Double`, `String`, or `null` -> `nil`), while writing clean numeric values or `NSNull` from Swift.

#### 4. `businesses/{bizId}/settings/products`
- Fields: `categories: [String]` (default when doc missing: `["General", "Equipment", "Cleaning", "Consulting"]`).

#### 5. `businesses/{bizId}/customers/{customerId}`
- Fields: `name: String` (read with `full_name ?? name` fallback as in `Sales.vue`/`Discounts.vue`), `email: String?`, `phone: String?`, `ic: String?`, `ordersCount: Int?` (used for `"Active"` vs `"New"` badge), `documents: [CustomerDocument]?` (`{ name: String, url: String, path: String, type: String, uploadedAt: String }`), `createdAt: Timestamp?`, `updatedAt: Timestamp?`.

#### 6. `businesses/{bizId}/discounts/{discountId}`
- Fields: `name: String`, `type: String` (`"percentage" | "fixed"`), `value: Double`, `expiresAt: String?` (`"YYYY-MM-DD"` or `null`), `productId: String?`, `productName: String?`, `customerId: String?`, `customerName: String?`, `createdAt: Timestamp?`.
- **Scope Rule:** Mutually exclusive optional scope: product-specific (`productId != nil`), customer-specific (`customerId != nil`), or global order discount (`productId == nil && customerId == nil`, only selectable when a registered customer is chosen in POS).

#### 7. `businesses/{bizId}/orders/{orderId}`
- Fields:
  - `orderNumber: String` (`"#\(last5DigitsOfEpochMs)"`)
  - `customerName: String` (default `"Walk-in Customer"`)
  - `customerId: String?`
  - `items: [OrderLineItem]`
  - `subtotal: Double` (raw subtotal before discounts)
  - `lineDiscountsTotal: Double`
  - `discountId: String?`, `discountName: String?`, `discountType: String?`, `discountValue: Double?`, `discountAmount: Double?`
  - `total: Double`, `paidAmount: Double`, `remainingAmount: Double`
  - `status: String` (`"Active" | "Scheduled" | "In Progress" | "Return Due" | "Completed" | "Cancelled" | "Processing"`)
  - `hasRentals: Bool`, `hasServices: Bool`
  - `serviceNotes: String?`, `completionNote: String?`
  - `paymentMethod: String` (`"Cash" | "QRIS" | "Card"`), `finalPaymentMethod: String?`
  - `paymentStatus: String` (`"Paid" | "Partial"`), `partialPercent: Int?`
  - `createdAt: Timestamp?`, `updatedAt: Timestamp?`, `completedAt: Timestamp?`, `settledAt: Timestamp?`
- **`OrderLineItem` fields:**
  - `productId: String`, `name: String`, `sku: String?`, `qty: Int`, `price: Double`
  - `rawSubtotal: Double?`, `lineDiscountAmount: Double?`, `subtotal: Double?`
  - `productDiscount: { name: String, amount: Double }?`
  - `isRental: Bool?`, `rateUnit: String?` (`"hour" | "day" | "month"`), `duration: Int?`, `rentalStartAt: Timestamp?`, `rentalEndAt: Timestamp?`
  - `isService: Bool?`, `scheduledAt: String?` (HTML `datetime-local` format `"YYYY-MM-DDTHH:mm"` or ISO8601), `estimatedDuration: String?`

#### 8. `businesses/{bizId}/ledger/{entryId}`
- Fields: `type: String` (`"income" | "expense"`), `category: String`, `remarks: String`, `amount: Double`, `date: String` (`"YYYY-MM-DD"`), `loggedByName: String?`, `loggedById: String?`, `receiptUrl: String?`, `createdAt: Timestamp?`.

#### 9. `businesses/{bizId}/chat/{messageId}` *(Deferred/Optional)*
- Fields: `text: String`, `senderId: String`, `senderName: String`, `senderRole: String`, `createdAt: Timestamp?`.

### 3.3 Mixed Date/Timestamp Decoding Helper
Web code writes a mix of Firestore `Timestamp`, ISO-8601 strings (`created_at`, `uploadedAt`), `"YYYY-MM-DD"` (`date`, `expiresAt`), and `"YYYY-MM-DDTHH:mm"` (`scheduledAt`). Create a centralized `Core/Utilities/DateParsing.swift`:
- `FlexibleDate`: decodes `Timestamp`, `ISO8601DateFormatter` (with & without fractional seconds), `"yyyy-MM-dd'T'HH:mm"`, and `"yyyy-MM-dd"`.
- Keep `"yyyy-MM-dd"` string formatting for `ledger.date` and `discounts.expiresAt` writes so web queries & displays never break.

---

## 4. Target Xcode Project Structure (MVVM)

```text
MicroOps/
├── App/
│   ├── MicroOpsApp.swift                 # @main, FirebaseApp.configure(), root scene
│   ├── AppState.swift                    # @Observable session state, active profile, business metadata, SessionPhase
│   ├── DependencyContainer.swift         # Live & mock service wiring
│   └── RootShellView.swift               # Switches Login / SelectProfile / Onboarding / MainShell + ToastOverlay
│
├── Core/
│   ├── Firebase/
│   │   └── FirebaseManager.swift
│   ├── Models/
│   │   ├── Business.swift
│   │   ├── UserProfile.swift
│   │   ├── Product.swift
│   │   ├── Customer.swift
│   │   ├── Discount.swift
│   │   ├── SalesOrder.swift
│   │   ├── LedgerEntry.swift
│   │   └── ChatMessage.swift
│   ├── Formatting/
│   │   └── CurrencyFormatter.swift       # Hardcoded IDR ("Rp 1.250.000")
│   ├── Utilities/
│   │   ├── DateParsing.swift
│   │   ├── FlexibleDecoders.swift
│   │   └── ImageCompressor.swift         # UIImage resize + JPEG compression
│   ├── PDF/
│   │   ├── ReceiptPDFGenerator.swift     # 80mm thermal-style PDF receipt
│   │   └── FinanceReportPDFGenerator.swift # A4 Financial Report PDF
│   ├── Storage/
│   │   └── StorageService.swift          # Upload/Delete with exact `business/...` paths
│   └── Theme/
│       └── AppTheme.swift                # #004D40, #4DB6AC, #F8F7F4, dark mode, ThemeManager
│
├── Shared/
│   ├── Feedback/
│   │   ├── ToastManager.swift
│   │   └── ToastOverlayView.swift
│   ├── Navigation/
│   │   ├── AppRoute.swift                # Typed routes + role permissions
│   │   ├── AppNavigationView.swift       # iPad NavigationSplitView / iPhone TabView + Drawer
│   │   └── AccountMenuView.swift         # Profile switcher, Business Settings, Dark Mode, Sign Out
│   ├── Components/
│   │   ├── AvatarView.swift
│   │   ├── StatusBadge.swift
│   │   ├── PinPadInputView.swift
│   │   └── CachedAsyncImage.swift
│   └── Views/
│       └── AccessDeniedView.swift
│
├── Features/
│   ├── Auth/
│   │   ├── Repositories/AuthRepository.swift
│   │   ├── ViewModels/{LoginViewModel,SignupViewModel,SelectProfileViewModel}.swift
│   │   └── Views/{LoginView,SignupView,SelectProfileView,PinUnlockSheet}.swift
│   ├── Onboarding/
│   │   ├── ViewModels/OnboardingViewModel.swift
│   │   └── Views/OnboardingView.swift
│   ├── Dashboard/
│   │   ├── ViewModels/DashboardViewModel.swift
│   │   └── Views/DashboardView.swift
│   ├── Sales/
│   │   ├── Repositories/SalesRepository.swift
│   │   ├── ViewModels/{SalesListViewModel,POSCheckoutViewModel,ReceiptViewModel}.swift
│   │   └── Views/{SalesView,AllOrdersSheet,POSCheckoutSheet,PaymentStepView,ReceiptSheet,CollectFinalPaymentSheet,CompleteServiceSheet}.swift
│   ├── Products/
│   │   ├── Repositories/ProductRepository.swift
│   │   ├── ViewModels/{ProductsListViewModel,ProductFormViewModel}.swift
│   │   └── Views/{ProductsView,AllProductsSheet,ProductFormView}.swift
│   ├── Customers/
│   │   ├── Repositories/CustomerRepository.swift
│   │   ├── ViewModels/{CustomersViewModel,CustomerDetailViewModel}.swift
│   │   └── Views/{CustomersView,AllCustomersSheet,AddCustomerSheet,CustomerDetailSheet}.swift
│   ├── Discounts/
│   │   ├── Repositories/DiscountRepository.swift
│   │   ├── ViewModels/DiscountsViewModel.swift
│   │   └── Views/{DiscountsView,DiscountFormSheet}.swift
│   ├── Finance/
│   │   ├── Repositories/FinanceRepository.swift
│   │   ├── ViewModels/FinanceViewModel.swift
│   │   └── Views/{FinanceView,AllLedgerSheet,LedgerEntryFormSheet,LedgerEntryDetailSheet,FinanceExportSheet}.swift
│   ├── Business/
│   │   ├── Repositories/BusinessRepository.swift
│   │   ├── ViewModels/BusinessSettingsViewModel.swift
│   │   └── Views/{BusinessSettingsView,AddStaffSheet}.swift
│   ├── Profile/
│   │   ├── ViewModels/ProfileViewModel.swift
│   │   └── Views/ProfileView.swift
│   └── Chat/ *(Optional Phase 7)*
│       ├── Repositories/ChatRepository.swift
│       ├── ViewModels/ChatViewModel.swift
│       └── Views/ChatSheetView.swift
│
└── Tests/
    ├── UnitTests/
    │   ├── POSCheckoutViewModelTests.swift
    │   ├── FinanceViewModelTests.swift
    │   ├── DashboardViewModelTests.swift
    │   ├── DiscountLogicTests.swift
    │   ├── RoleAccessTests.swift
    │   └── ModelDecodingTests.swift
    └── UITests/
```

---

## 5. Cross-Cutting Systems Design (SwiftUI + MVVM)

### 5.1 Session State Machine & Role-Based Access (`AppState.swift`)
Replaces `src/app/router/index.js` (`router.beforeEach`) and `useAuthStore`:

```swift
enum SessionPhase: Equatable {
    case loading
    case unauthenticated          // -> LoginView / SignupView
    case profileSelection         // Firebase user exists, no active profile -> SelectProfileView
    case onboarding               // Active profile is Owner & onboardingCompleted == false -> OnboardingView
    case authenticated            // Active profile unlocked -> Main Navigation Shell
}
```

**Role Access Matrix (exact parity with `src/app/router/index.js` and `Sidebar.vue`):**

| Route / Screen | Allowed Roles | Default Landing Route |
|---|---|---|
| `Dashboard` | `Owner`, `Manager` | `Owner`, `Manager` |
| `Finance` | `Owner`, `Manager` | — |
| `Sales & Orders` | `Owner`, `Cashier` | `Cashier` |
| `Products` (`+ Add/Edit`) | `Owner`, `Manager`, `Cashier` | — |
| `Customers` | `Owner`, `Cashier` | — |
| `Discounts` | `Owner`, `Manager`, `Cashier` | — |
| `Business Settings` | `Owner`, `Manager` | — |
| `User Profile` | All profiles (`Owner`, `Manager`, `Cashier`, `Staff`) | `Staff` (or `AccessDeniedView` on restricted tabs) |

- Switching profile (`Switch Profile`) clears `activeProfile = nil` without calling `Auth.auth().signOut()`, transitioning `phase` back to `.profileSelection`.
- Signing out (`Sign Out`) calls `try Auth.auth().signOut()`, clears `activeProfile` and business listeners, and transitions to `.unauthenticated`.
- **Listener Lifecycle:** All real-time Firestore collection listeners (`products`, `orders`, `customers`, `discounts`, `ledger`) are scoped to `businessId` and started/cancelled cleanly when entering/leaving `.authenticated`.

### 5.2 Currency Formatting (`CurrencyFormatter.swift`)
Replaces `src/shared/stores/currency.js`:
- Hardcoded currency: `IDR`, symbol `"Rp"`.
- Format rule: `Rp ` + integer-rounded value with `id_ID` grouping separators (`.` thousands separator, no decimals), e.g., `Rp 150.000`.
- Note: `Discounts.vue` line 88 (`fmtValue`) formats fixed discount as `Rp50000.00` while `Sales.vue` uses `fmtMoney` (`Rp 50.000`). Standardizing on `CurrencyFormatter.format(_:)` (`Rp 50.000`) across the iOS app is cleaner and matches `plan/currency-cleanup.md`.

### 5.3 Theme & Design Tokens (`AppTheme.swift`)
Replaces `src/style.css` and `useDarkMode.js`:
- **Colors:**
  - `brandPrimary`: `#004D40` (dark teal; dark mode text/accent `#2DD4BF` / Tailwind `teal-400`)
  - `brandAccent`: `#4DB6AC`
  - `surfaceBackground`: Light `#F8F7F4`, Dark `#111827` (`gray-900`)
  - `cardBackground`: Light `#FFFFFF`, Dark `#1F2937` (`gray-800`)
  - `profileSelectionBackground`: `#141414` (Netflix-style dark screen)
- **Dark Mode:** `ThemeManager` stores `appearancePreference` (`system` / `light` / `dark`) via `@AppStorage` and applies `.preferredColorScheme(...)` at the root `WindowGroup`.

### 5.4 Image Compression & File Uploads (`ImageCompressor.swift` + `StorageService.swift`)
Replaces HTML5 `<canvas>` compression in `products.js`, `Profile.vue`, `BusinessProfile.vue`, `Finance.vue`:
- Resize `UIImage` preserving aspect ratio so longest edge (or width) does not exceed:
  - Avatar (`Profile`): max `400×400`, JPEG quality `0.82`
  - Product image: max width `800`, JPEG quality `0.85`
  - Business logo: max width `1024`, JPEG quality `0.85`
  - QRIS QR: max width `1024`, JPEG quality `0.90`
  - Finance receipt: max width `1200`, JPEG quality `0.85`
- Customer document uploads (`CustomerDetailSheet` & `AddCustomerSheet`) support images (`PhotosPicker` / camera) and documents (`.pdf`, `.doc`, `.docx` via `.fileImporter`) without lossy conversion, preserving `name`, `url`, `path`, `type` MIME type, and `uploadedAt`.

### 5.5 Toast & Feedback (`ToastManager.swift`)
Replaces `useToastStore`:
- Supports `.loading(message) -> UUID`, `.success(message)` (auto-dismiss `3.5s`), `.error(message)` (auto-dismiss `5.0s`), and `.replace(id, type, message)`.
- Rendered as a non-blocking top/bottom overlay via a root `ViewModifier`.

### 5.6 Native PDF Generation (`ReceiptPDFGenerator.swift` & `FinanceReportPDFGenerator.swift`)
Replaces `jsPDF` + `jspdf-autotable`:
- **Receipt PDF (`Sales`):** `UIGraphicsPDFRenderer` with `80mm` width (`~226.77 pt`) and dynamic height calculated from item count & notes. Includes `#004D40` header band, `PAID`/`PARTIAL` badge, item breakdown (rental rate/duration, service schedule/estimated duration, item discount strikethrough), subtotal, discounts, total, paid now, balance due, service/completion notes, and footer. Exposed via iOS `ShareLink` / `UIActivityViewController` (replacing both `Export PDF` and `Share` web actions cleanly) and `PDFView` preview.
- **Financial Report PDF (`Finance`):** A4 (`595.2 × 841.8 pt`) multi-page `UIGraphicsPDFRenderer` document with date range header (`businessName · from – to`), Summary table (`Net Balance`, `Total Income`, `Total Expenses`), Expense Breakdown by group (`Cost of Goods`, `Overhead`, `Operations`, `Other`), Income Entries table, Expense Entries table, and page footer (`Generated by MicroOps · Page X of Y`).
  - **Bug Fix vs Web:** `Finance.vue` reads `authStore.user?.businessName` which was never populated on login/signup in web. Ensure `AppState.business?.name` is passed into `FinanceViewModel` so the PDF header displays the actual business name!

---

## 6. Feature-by-Feature MVVM Specifications

### 6.1 Auth, Profile Selection & Onboarding
- **Models:** `UserProfile`, `UserRole`, `Business`
- **AuthRepository:**
  - `signIn(email:password:)` → Firebase `Auth.auth().signIn(...)` → transition to `.profileSelection`. Map `AuthErrorCode` (`wrongPassword`, `userNotFound`, `invalidEmail`, `invalidCredential`) to `"Incorrect email or password."`
  - `signUp(email:password:fullName:pin:)`:
    1. Validate locally: `password == confirmPassword`, `password.count >= 6`, `pin.count == 4 && pin.allSatisfy(\.isNumber)`.
    2. `Auth.auth().createUser(...)` + update `displayName`.
    3. Write `businesses/{uid}` (`owner_email`, `created_at`, `onboardingCompleted: false`, `businessTypes: ["service", "rental"]`, `currency: "IDR"`).
    4. Write `businesses/{uid}/profiles/owner` (`full_name`, `role: "Owner"`, `pin`, `created_at`).
    5. Set active profile in `AppState` immediately → `.onboarding`.
  - `fetchProfiles(businessId:)` & `fetchBusiness(businessId:)`
- **`SelectProfileViewModel`:**
  - Loads `businesses/{uid}/profiles`.
  - **Auto-prompt parity:** If `profiles.count == 1`, immediately opens the PIN modal for that single profile.
  - Verifies 4-digit PIN locally against `profile.pin`. On match, fetches `businesses/{uid}` to read `onboardingCompleted` (for `Owner`) and business `name`/`logoUrl`, sets `AppState.activeProfile`, and routes to `OnboardingView` (if Owner & incomplete) or role default view (`Owner`/`Manager` → `Dashboard`, `Cashier` → `Sales`).
- **`OnboardingViewModel`:**
  - Form: `name` (required), `address`, `phone`, `website`.
  - `completeOnboarding()` merges fields + `businessTypes: ["service", "rental"]`, `currency: "IDR"`, `onboardingCompleted: true` into `businesses/{uid}` and updates `AppState`.

### 6.2 Products & Categories
- **Models:** `Product` (`Service` | `Rental`), `ProductCategorySettings`
- **`ProductsListViewModel`:**
  - Subscribes to `businesses/{bizId}/products`.
  - Sorts descending by `updatedAt ?? createdAt`.
  - Main list displays latest 15 items; `"View All"` sheet displays full sorted list with type badge, SKU, category, `customStatus` warning pill, price/rate unit, and availability (`Rental`: `Available`/`Rented`, `Service`: `~duration hr(s)/day(s)`).
- **`ProductFormViewModel` (shared Add & Edit):**
  - Loads categories from `businesses/{bizId}/settings/products` (fallback: `["General", "Equipment", "Cleaning", "Consulting"]`), supports inline add/remove category persisting immediately.
  - Fields: `type` (`Service` / `Rental`), `category`, `name` (required), `price` (required), `sku`, `customStatus`, `image` (pick/remove).
  - Rental fields: `rateUnit` (`hour` / `day`), `maxDuration`, `stock` (units available). On new Rental creation, sets `rentalStatus = "Available"`.
  - Service fields: `serviceDurationUnit` (`hour` / `day`), `serviceDuration`, `defaultNotes`.
  - Supports image upload to `business/{bizId}/products/{productId}/image.jpg` after doc creation/update, plus item deletion (in Edit mode) with confirmation alert.

### 6.3 Customers & Documents
- **Models:** `Customer`, `CustomerDocument`
- **`CustomersViewModel`:**
  - Subscribes to `businesses/{bizId}/customers`.
  - Sorts descending by `updatedAt ?? createdAt`. Main table shows latest 15; `"View All"` sheet adds search across `name`, `phone`, `email`, `ic`.
  - Status pill: `ordersCount > 0 ? "Active" : "New"`.
  - `AddCustomerSheet`: requires `name` and `phone` (matching `Customer.vue`), optional `email`, `ic`, and optional initial document upload (`business/{bizId}/customers/{newId}/{epochMs}_{sanitizedName}` + `arrayUnion` on `documents`).
- **`CustomerDetailViewModel`:**
  - Edits `name`, `email`, `phone`, `ic`. (Note: in web `CustomerDetailModal.vue`, Save requires `name` and `email`; consider allowing optional `email` if created without email, or preserve warning if empty—recommend requiring `name` and validating `email` format only if non-empty, or matching web explicitly after product sign-off).
  - Delete customer with confirmation alert.
  - Document manager: preview image/PDF/DOC badge, open in `QuickLook` / `SFSafariViewController`, upload new document, delete document (`Storage.delete` ignoring missing object + `arrayRemove` from Firestore `documents`).
  - Quick actions: Email (`mailto:`) and WhatsApp (`https://wa.me/{digits}`).

### 6.4 Discounts
- **Models:** `Discount`, `DiscountType` (`percentage` | `fixed`)
- **`DiscountsViewModel`:**
  - Subscribes to `businesses/{bizId}/discounts`.
  - Computes `activeDiscounts` (where `expiresAt == nil` or `expiresAt >= now`) and `productDiscountMap` (`[productId: Discount]`).
  - Create/Edit modal: `name`, `type` (`percentage` / `fixed`), `value`, `expiresAt` (optional date), mutually exclusive scope selector:
    - `productId` (auto-applies per line item in POS) → clears `customerId`
    - `customerId` (shown in POS only when that customer is selected) → clears `productId`
    - Neither → order-wide discount available for any registered customer at checkout.
  - Delete discount action in edit modal.

### 6.5 Sales & POS (`Sales.vue` — Largest Module)
Split cleanly into 3 focused ViewModels to avoid a monolithic 1,400-line file:
1. **`SalesListViewModel`:**
   - Subscribes to `businesses/{bizId}/orders`, sorted descending by `updatedAt ?? createdAt`. Main list shows latest 15; `"View All"` sheet searches by `orderNumber` or `customerName`.
   - **Live Rental Countdown Timer:** Uses a 1-second timer (only while active/foregrounded) to display `Xh Ym Zs` / `Ym Zs` / `"Time Up"` for `Active` rental orders. When `rentalEndAt <= now`, guards with `completingOrderIDs: Set<String>` and calls `completeRentalOrder`:
     - Updates order status to `"Return Due"` (if `paymentStatus == "Partial"`) or `"Completed"` (+ `completedAt`) if fully paid.
     - Resets each rental item's product doc `rentalStatus` back to `"Available"`.
   - **Order Actions:**
     - `Scheduled` → `In Progress` (`advanceServiceOrder`)
     - `In Progress` → opens `CompleteServiceSheet` with optional `completionNote` → `Completed` (`completeServiceOrder`)
     - `Return Due` → opens `CollectFinalPaymentSheet` (`Cash` | `QRIS` | `Card`, shows business QRIS QR when `QRIS` selected) → updates `status: "Completed"`, `paymentStatus: "Paid"`, `remainingAmount: 0`, `partialPercent: nil`, `finalPaymentMethod`, `completedAt`.
     - Non-rental `Partial` → `Settle` button (`settleBalance` → `paymentStatus: "Paid"`, `remainingAmount: 0`, `partialPercent: nil`, `settledAt`).
     - Tap customer name (when `customerId != nil`) → opens `CustomerDetailSheet`.
     - Tap row / receipt icon → opens `ReceiptSheet` in view mode.

2. **`POSCheckoutViewModel`:**
   - Two-step checkout flow (`Step 1: Catalog & Cart` → `Step 2: Awaiting QRIS/Card Payment` → `Step 3: Receipt`; `Cash` skips Step 2 directly to order creation + Step 3).
   - **Catalog Filtering:** Type tabs (`All`, `Service`, `Rental`) + category chips (only categories actually used by existing products, ordered by `settings/products.categories`).
   - **Cart Rules:**
     - `Rental`: disabled if `rentalStatus == "Rented"`. Toggle Reserve/Reserved (`qty = 1`), duration stepper/input (`1...(maxDuration ?? 999)`), billing unit switcher (`hour`, `day`, `month`). Effective rate conversion:
       - `hour` base → `day` (`* 24`), `month` (`* 24 * 30`)
       - `day` base → `month` (`* 30`)
     - `Service`: quantity `+/-` (unlimited stock). On first increment (`0 → 1`), if `product.defaultNotes` is non-empty and `serviceOrderNotes` is empty, pre-fill `serviceOrderNotes`. Shows per-item `DatePicker` for `scheduledAt`.
     - `customStatus` warning banner shown in summary if any cart item has a non-empty `customStatus`.
   - **Pricing & Discounts:**
     - Auto-applies `productDiscountMap[productId]` per line item (`percentage` rounded to nearest integer via `round(raw * value) / 100` — or integer Rupiah rounding—verify exact parity: `(rawSubtotal * value).rounded() / 100`; `fixed` capped at `rawSubtotal`).
     - Order-level discount dropdown: enabled **only when a registered customer (`selectedCustomerId`) is selected**; filters `activeDiscounts` where `productId == nil` and (`customerId == nil || customerId == selectedCustomerId`).
     - Partial payment toggle: enabled **only when cart has rental items AND a registered customer is selected**. Slider `10%...90%` step `5%` (default `50%`).
   - **Order Creation (`createOrder`):**
     - Writes `businesses/{bizId}/orders` with `rentalStartAt` and `rentalEndAt` (`msPerUnit`: hour `3_600_000`, day `86_400_000`, month `2_592_000_000`).
     - Status determined by: `hasRentals ? "Active" : hasServices ? "Scheduled" : "Completed"`.
     - Updates each rental item's product doc `rentalStatus = "Rented"`. (Recommend using a Firestore `WriteBatch` in iOS for atomicity).

3. **`ReceiptViewModel`:**
   - Renders step-3 receipt (both newly created and historical view-only orders), generates 80mm PDF via `ReceiptPDFGenerator`, and triggers native `ShareLink`.

### 6.6 Finance & PDF Export
- **Models:** `LedgerEntry`, `LedgerEntryType` (`income` | `expense`), `ExpenseGroup`
- **`FinanceViewModel`:**
  - Combines:
    - **Auto-derived Sales Income:** `salesStore.orders` where `paymentStatus == "Paid"` → mapped to readonly `LedgerEntry` (`id: "sale-\(order.id)"`, `category: "Product Sales"`, `remarks: "\(orderNumber) · \(customerName)"`, `origin: .sale`).
    - **Manual Ledger Entries:** `businesses/{bizId}/ledger` (`origin: .manual`, editable/deletable).
  - Computes `totalIncome`, `totalExpenses`, `totalBalance = totalIncome - totalExpenses`.
  - **Expense Grouping (`EXPENSE_GROUPS`):**
    - `Cost of Goods`: `["Procurement"]`
    - `Overhead`: `["Rent / Mortgage", "Salaries", "Insurance"]`
    - `Operations`: `["Bills & Utilities", "Marketing", "Maintenance", "Transport"]`
    - `Other`: everything else (including `"Equipment"` and custom categories)
  - Income/Expense tables show latest 15 (with expense group filter chips); `"View All"` sheet adds search (`category`, `remarks`) and category chip filter.
  - Add Entry modal: Date (`DatePicker` stored as `"YYYY-MM-DD"`), Category picker (predefined lists + `"+ Add New Category"` custom input), Remarks, Amount (`Rp`), optional Receipt photo upload (`business/{bizId}/transactions/{docId}/receipt.jpg`), and `loggedByName` / `loggedById` from active profile.
  - Detail modal: full view + full-size receipt viewer + delete button (disabled for `readonly` auto-sales entries).
  - PDF Export dialog: `from` / `to` date range (defaults to 1st of current month through today) → `FinanceReportPDFGenerator` → `ShareLink` / preview.

### 6.7 Dashboard & Analytics (Apple `Charts`)
- **`DashboardViewModel`:**
  - **KPIs:**
    - `totalRevenue`: sum of `order.total` for orders with `paymentStatus == "Paid"` (abbreviated formatting: `>= 1M` → `X.XM`, `>= 1K` → `X.XK`, else `0.00`).
    - `netProfit`: `finance.totalIncome - finance.totalExpenses` (red when `< 0`).
    - `totalOrders`: `orders.count`.
  - **4 Charts (using Swift `Charts` framework):**
    1. **Revenue vs Expenses (Last 6 Months):** Grouped `BarMark` comparing paid order totals per month vs `allExpenses` per month.
    2. **Daily Sales Trend (Last 14 Days):** `LineMark` + `AreaMark` of paid order totals per day.
    3. **Top Products (Donut):** `SectorMark(innerRadius: .ratio(0.65))` showing top 5 products by paid revenue contribution (fallback `"No sales yet"`).
    4. **Order Status (Donut):** `SectorMark(innerRadius: .ratio(0.65))` counting `['Paid', 'Processing', 'Active', 'Cancelled']` matching `(o.paymentStatus == s) || (o.status == s)` (exact parity with `useDashboardAnalytics.js` lines 117–123).

### 6.8 Business Settings, Staff Management & User Profile
- **`BusinessSettingsViewModel`:**
  - Loads & updates `businesses/{bizId}`: `name`, `address`, `phone`, `website`, `bankName` (picker with existing Malaysian/regional banks or editable), `accountNumber`, `accountName`, `qrisId`, `logoUrl`, `qrisQrUrl`.
  - Logo upload (`business/{bizId}/profile/avatar.jpg`) and QRIS QR upload (`business/{bizId}/profile/qris_qr.jpg`).
  - Staff Management (`businesses/{bizId}/profiles`): list profiles, add staff (`full_name`, `role` in `[Owner, Manager, Cashier]`, 4-digit `pin`, ID `staff_{epochMs}`), delete staff (prevent deleting `"owner"`).
- **`ProfileViewModel`:**
  - Edit active profile's `full_name`, `role` (editable **only** when `activeProfile.role == .owner`), and avatar (`business/{bizId}/users/{profileId}/avatar.jpg`).
  - Change PIN: fetches current doc from Firestore to verify `currentPin == snap.pin`, validates `newPin == confirmPin` and `newPin.count == 4`, updates `pin`.

---

## 7. Phased Execution Roadmap

### Phase 0 — Xcode Project & Firebase Foundation
- [ ] Create Xcode project (`MicroOps`, SwiftUI App lifecycle, minimum deployment **iOS 17.0 / iPadOS 17.0**).
- [ ] Add Swift Package dependencies via SPM: `firebase-ios-sdk` (`FirebaseAuth`, `FirebaseFirestore`, `FirebaseStorage`).
- [ ] Add `GoogleService-Info.plist` for the exact Firebase project currently configured in `.env` (`VITE_FIREBASE_*`).
- [ ] Implement `AppTheme`, `CurrencyFormatter`, `DateParsing`, `FlexibleDecoders`, `ImageCompressor`, `ToastManager`, and `StorageService`.
- [ ] Set up `UnitTests` target and add decoding tests against real JSON/Firestore fixtures exported from the web app.

### Phase 1 — Auth, Profile Switcher & Onboarding
- [ ] Implement `Business`, `UserProfile`, `UserRole`, and `AuthRepository`.
- [ ] Implement `AppState` session phase state machine + `NavigationSplitView` / `TabView` role-gated shell + `AccessDeniedView`.
- [ ] Build `LoginView` + `LoginViewModel`, `SignupView` + `SignupViewModel`.
- [ ] Build `SelectProfileView` + `PinUnlockSheet` + `SelectProfileViewModel` (including single-profile auto-prompt).
- [ ] Build `OnboardingView` + `OnboardingViewModel`.
- **Milestone Gate:** Sign up a new business on iOS → complete onboarding → switch profile → unlock with PIN → verify created Firestore docs load cleanly on the Vue web app and vice versa.

### Phase 2 — Products, Customers & Discounts
- [ ] Implement `Product`, `ProductRepository`, `ProductsListViewModel`, `ProductFormViewModel`, `ProductsView`, `ProductFormView` (including dynamic categories in `settings/products` and photo upload).
- [ ] Implement `Customer`, `CustomerRepository`, `CustomersViewModel`, `CustomerDetailViewModel`, `CustomersView`, `AddCustomerSheet`, `CustomerDetailSheet` (including image/PDF/DOCX attachments & WhatsApp/Email links).
- [ ] Implement `Discount`, `DiscountRepository`, `DiscountsViewModel`, `DiscountsView`, `DiscountFormSheet`.
- **Milestone Gate:** Full CRUD parity across Products, Customers (+ documents), and Discounts verified against live Firestore + Storage.

### Phase 3 — Sales, POS Checkout & Receipt PDF
- [ ] Implement `SalesOrder`, `OrderLineItem`, `SalesRepository`.
- [ ] Implement `POSCheckoutViewModel` + `POSCheckoutSheet` + `PaymentStepView` (rental duration/unit pricing conversion, service scheduling + default notes, product auto-discounts, customer-scoped order discounts, partial deposit slider, customStatus warnings).
- [ ] Implement `SalesListViewModel` + `SalesView` (live 1s rental countdown + auto-completion to `Return Due` / `Completed` + product `rentalStatus` reset, service status advancement + completion note, `CollectFinalPaymentSheet`, `Settle` balance).
- [ ] Implement `ReceiptPDFGenerator` + `ReceiptSheet` + `ShareLink`.
- **Milestone Gate:** Complete end-to-end rental (with partial deposit → countdown expiry → Return Due → Collect Final Payment) and service (Scheduled → In Progress → Completed) flows across web and iOS concurrently.

### Phase 4 — Finance Ledger & A4 Report PDF
- [ ] Implement `LedgerEntry`, `ExpenseGroup`, `FinanceRepository`.
- [ ] Implement `FinanceViewModel` (merging paid sales orders + manual ledger entries, expense group breakdown & filtering, search, receipt upload).
- [ ] Implement `FinanceView`, `LedgerEntryFormSheet`, `LedgerEntryDetailSheet`, `AllLedgerSheet`.
- [ ] Implement `FinanceReportPDFGenerator` + `FinanceExportSheet`.
- **Milestone Gate:** Paid orders on iOS/Web appear automatically in Income; manual entries + receipts sync; exported A4 PDF matches web report structure.

### Phase 5 — Dashboard & Native Charts
- [ ] Implement `DashboardViewModel` computing KPIs and 4 chart datasets.
- [ ] Implement `DashboardView` using Apple `Charts` (`BarMark`, `LineMark`+`AreaMark`, `SectorMark` donuts) with full Dark Mode support.
- **Milestone Gate:** KPIs and chart totals match the web Dashboard side-by-side for the same business dataset.

### Phase 6 — Business Settings, Staff & User Profile
- [ ] Implement `BusinessRepository`, `BusinessSettingsViewModel`, `BusinessSettingsView`, `AddStaffSheet` (logo upload, QRIS QR upload, bank details, staff CRUD).
- [ ] Implement `ProfileViewModel` & `ProfileView` (avatar upload, name/owner-only role edit, PIN verification & update).
- **Milestone Gate:** Staff created on iOS can unlock on Web; QRIS QR uploaded on iOS renders in POS Step 2 on Web.

### Phase 7 — Polish, Optional Chat & Pre-Release Hardening
- [ ] *(Optional, if re-enabled in product)* Implement `ChatRepository`, `ChatViewModel`, `ChatSheetView` (`businesses/{bizId}/chat`, unread count via `@AppStorage` `chat_last_seen_{bizId}_{profileId}`).
- [ ] Offline persistence verification (Firestore iOS SDK offline cache is enabled by default; verify optimistic UI & pending writes behavior for rentals/orders).
- [ ] Accessibility (Dynamic Type, VoiceOver labels), iPad multitasking split-screen layout QA, and memory/timer leak audit (`Instruments`).

---

## 8. Verification & Risk Mitigation Checklist

### 8.1 High-Risk Edge Cases to Validate
1. **Storage Path Mismatch (`business/` vs `businesses/`):** Double-check every `Storage.storage().reference(withPath:)` string matches Section 3.1.
2. **Mixed Numeric/Empty-String Fields on `products`:** Ensure `FlexibleInt`/`FlexibleDouble` decoding handles `""` written by Vue forms for `maxDuration`, `serviceDuration`, and `stock`.
3. **Decimal Precision in IDR & Discounts:** Line discounts and partial percentages use integer-rounded math in JS (`Math.round(x * pct) / 100` where `x` is integer Rupiah). Verify unit tests match JS outputs to the Rupiah.
4. **Concurrent Rental Expiry Writers:** If both Web and iOS are open when a rental expires, both may trigger `completeRentalOrder`. Because the update sets idempotent fields (`status: "Return Due" | "Completed"`, `rentalStatus: "Available"`), ensure Firestore Security Rules allow idempotent updates and avoid destructive overwrites.
5. **Client-Side PIN Security Note:** Currently, `profiles/{profileId}.pin` is stored in plaintext and verified client-side in `SelectProfile.vue` and `Profile.vue`. Keep schema parity for migration, and track server-side PIN hashing / Cloud Function verification as a post-migration security improvement.
6. **Firebase Rules Audit:** Before App Store release, verify Firestore Security Rules and Storage Rules permit authenticated `request.auth.uid == businessId` access for all iOS write paths (including `WriteBatch` order + product status updates).

### 8.2 Definition of Done (Migration Complete)
- [ ] All Unit Tests (`POSCheckoutViewModelTests`, `FinanceViewModelTests`, `DashboardViewModelTests`, `DiscountLogicTests`, `RoleAccessTests`, `ModelDecodingTests`) pass 100%.
- [ ] All 4 user roles (`Owner`, `Manager`, `Cashier`, `Staff`) verified against the RBAC matrix on both iPhone and iPad.
- [ ] Cross-client smoke test passes: records created on Web render cleanly on iOS, and records created on iOS render cleanly on Web without console/decoding errors.
- [ ] Both PDF generators (`ReceiptPDFGenerator` and `FinanceReportPDFGenerator`) produce valid, shareable PDFs with real `businessName` and `IDR` formatting.
