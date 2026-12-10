## Background

I've been working on adapting the new Frappe Books for real-world small retail businesses, particularly those where smartphones are the primary devices for managing sales, purchases, inventory, and finances.

During this process, I identified several opportunities to improve mobile usability, customization, reporting, and extensibility. I have already implemented or prototyped several of these improvements in my fork.

The main objective is to make Frappe Books more flexible and mobile-friendly while minimizing the need to modify or maintain a separate fork of the core frontend.

## 1. Configurable dashboard cards

Allow developers to register custom dashboard cards through backend configuration. Each card could support a title, icon, metric provider, target route or report, predefined report filters, semantic color, display order, visibility, and permissions.

Colors could represent the financial meaning of metrics, such as income, expenses, profit, assets, or liabilities. Applicable dashboard filters should be preserved when a user opens a report from a card. Custom applications should be able to introduce their own metrics without modifying the core frontend.

**Reference:** [FadlCustomCards.vue](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/pages/Dashboard/FadlCustomCards.vue)

<details>
<summary>Dashboard screenshot</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/01-dashboard.png" width="720" alt="Custom dashboard cards">

</details>

## 2. Backend-driven dashboard filters

Allow additional date ranges to be registered through the backend rather than hardcoded in the frontend: Today, Yesterday, Last 3 days, This/Last week, This/Last month, This/Last quarter, This/Last year, and Custom date range.

Introduce a warehouse filter for relevant dashboard metrics, initially selecting the configured default warehouse. Pass the applicable period and warehouse filters to linked reports.

**Reference:** [FadlPeriodSelector.vue](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/pages/Dashboard/FadlPeriodSelector.vue)

<details>
<summary>Date range selector</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/02-date-ranges.png" width="250" alt="Date range selector">

</details>

## 3. Backend-driven mobile bottom navigation

Allow backend metadata to define the label, icon, route, order, visibility, and permissions of mobile tabs. A retailer might prefer Dashboard | POS | Purchases | Search | More, while another business might prioritize inventory or customers.

The frontend should render the provided configuration rather than hardcode specific modules or routes.

**Reference:** [fadlTabs.ts](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/mobile/fadlTabs.ts)

<details>
<summary>Mobile navigation</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/03-mobile-navigation.png" width="500" alt="Mobile tabs">

</details>

## 4. Mobile-friendly More page based on sidebar metadata

I implemented a dedicated More page that presents existing navigation entries as grouped, touch-friendly cards (Common, Sales, Purchases, etc.). Instead of maintaining a separate hardcoded navigation configuration, the page should reuse sidebar metadata received from the backend. New sidebar entries registered by custom apps should automatically appear, subject to permissions and visibility rules.

**Reference:** [FadlMorePage.vue](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/pages/FadlMore/FadlMorePage.vue)

<details>
<summary>More page screenshots</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/04-more-page.png" width="250" alt="More page"> <img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/04-more-purchases.png" width="250" alt="Purchase shortcuts">

</details>

## 5. Contextual Stock Entry shortcuts

Make Stock Entry easier to understand by introducing contextual navigation entries with predefined list filters and document creation defaults, without introducing additional DocTypes or duplicating business logic. For example, Stock Receipt, Stock Issue, Stock Transfer, Stock Surplus, and Stock Shortage could link to existing functionality where supported.

The same metadata mechanism could be reused for other DocTypes.

## 6. Unified debt and loan management

Many small retailers lend and borrow money independently of sales and purchases and often use separate applications such as Saldo to track debts.

A dedicated mobile-friendly page could provide a unified view of outstanding sales and purchase invoices, standalone loans given and received, partial/full repayments, opening balances, transaction history, and net balances per party.

For example, consider two outstanding sales invoices of 500 and 300 and a standalone loan of 200. If the party repays 600, the system could allocate 500 to the oldest invoice, 100 to the next invoice, leaving 200 in invoice debt and 200 in standalone debt. Once applicable invoice balances are cleared, further repayments could be allocated to standalone debt; excess payments could be treated as advances where appropriate.

ERPNext's payment allocation and reconciliation concepts could serve as a reference. A simplified page with two primary actions (Give money / Receive money) would make this workflow accessible to small businesses. The underlying accounting distinction between receivables, payables, loans, and advances must remain intact, and allocation must respect the applicable accounts and accounting rules. This larger feature requires separate architectural discussion.

**Reference:** [FadlLoan models](https://github.com/qosimjon123/frappe-books/tree/develop/frontend/models/baseModels/FadlLoan)

## 7. Item Group filter in mobile POS

Add an easily accessible Item Group filter to mobile POS, allowing cashiers to switch categories quickly without searching for individual items. I implemented a touch-friendly bottom sheet for selecting available Item Groups.

**Reference:** [FadlPOSFilter.vue](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/pages/POS/FadlPOSFilter.vue)

<details>
<summary>Mobile POS category filter</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/07-pos-item-group.png" width="270" alt="Item Group selector">

</details>

## 8. Generic and extensible report pages

Introduce reusable report components supporting configurable columns and filters, grouping, expandable rows, group subtotals, grand totals, sorting, drill-down navigation, and mobile-friendly layouts.

For example, an inventory valuation report could show total stock value per Item Group (Winter Clothing: 120,000; Summer Clothing: 80,000; Accessories: 35,000; Total: 235,000). Expanding a group could reveal individual items, quantities, valuation rates, and stock values. Users should be able to filter by warehouse and Item Group.

A generic report renderer would reduce duplication and allow custom apps to introduce reports without implementing separate Vue pages for each one.

## 9. Metadata-driven frontend architecture and extension points

The common architectural principle behind these proposals is to minimize hardcoded business-specific frontend configuration wherever practical.

Potential extension points include dashboard cards, date ranges, filters, sidebar entries, mobile tabs, contextual DocType shortcuts, report definitions, custom routes/pages, and POS extensions.

Generic frontend components could render backend-provided configurations while UI behavior and interactive components remain on the frontend. Stable extension contracts would reduce the need for frontend forks, simplify upgrades, reduce merge conflicts, and encourage third-party extensions.

## 10. Data Import performance and progress feedback

When importing approximately 500 records, the interface becomes unresponsive and appears to freeze. There is insufficient feedback to tell whether the import is still running.

Suggested improvements include non-blocking processing, progress indicators, processed/total record counts, success/failure counts, clear validation errors, background processing where appropriate, and a completion summary. The interface should remain responsive throughout the import operation. The exact cause requires further investigation.

## 11. Localization issues with default Warehouse and UOM

I encountered default Warehouse and Unit of Measure references that stop resolving correctly after changing the application language. It appears that some defaults depend on names that differ between localized configurations.

Expected behavior: default document references remain valid regardless of language; translated display labels are separated from persistent identifiers where necessary; existing accounting and inventory documents remain unaffected. The underlying cause requires investigation.

## 12. Continuous barcode scanning experience on mobile POS

I implemented an alternative mobile scanning experience in which the camera and product catalog remain visible simultaneously. When the scanner is activated, non-essential header and POS session information are temporarily hidden, while the camera preview, product catalog, and cart remain accessible.

Cashiers can continuously scan multiple products and immediately see quantities and cart totals update without repeatedly opening and closing the scanner. Appropriate duplicate-scan protection and feedback should be included.

**Reference:** [Mobile scanner components](https://github.com/qosimjon123/frappe-books/tree/develop/frontend/src/mobile/scan)

<details>
<summary>Continuous scanning prototype</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/12-continuous-scanning.png" width="300" alt="Camera, catalog and cart simultaneously visible">

</details>

## 13. Improved mobile cart editing UX

The current bottom sheet for editing individual cart items is not particularly convenient on smaller screens. Kyte POS provides a useful interaction reference.

Possible improvements include larger touch targets, a dedicated numeric keypad, easier quantity and unit-price editing, fixed-amount and percentage discounts, clear item removal, immediate recalculation, and full-screen editing or a more spacious bottom sheet.

Tapping a cart item could reveal Quantity | Unit Price | Discount actions, each opening a touch-friendly numeric input interface. Similar interaction patterns could improve cash payment entry. The objective is not to copy Kyte's interface, but to adopt convenient mobile interaction patterns.

<details>
<summary>Current Books cart editor</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/13-books-cart-edit.png" width="300" alt="Books cart bottom sheet">

</details>

<details>
<summary>Kyte POS — UX reference</summary>

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/13-kyte-cart-actions.png" width="220" alt="Cart actions"> <img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/13-kyte-quantity.png" width="220" alt="Quantity keypad"> <img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/13-kyte-price.png" width="220" alt="Unit price keypad">

<img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/13-kyte-discount.png" width="220" alt="Discount editing"> <img src="https://raw.githubusercontent.com/qosimjon123/frappe-books-issue-assets/main/screenshots/13-kyte-cash-keypad.png" width="220" alt="Cash payment keypad">

</details>

## Reference implementation

https://github.com/qosimjon123/frappe-books/tree/develop

Most of my custom frontend components and utilities are isolated in files prefixed with `Fadl` or `fadl`. These implementations are practical references and proofs of concept, rather than final upstream solutions. Some still require direct frontend modifications, demonstrating the need for standardized extension points.

Additional references: [Custom routes](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/fadlRoutes.ts), [Custom sidebar entries](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/utils/fadlSidebarItems.ts), and [Scanner overlay](https://github.com/qosimjon123/frappe-books/blob/develop/frontend/src/mobile/scan/FadlScanOverlay.vue).

## Discussion

I understand that these improvements may require separate issues and pull requests, but several share the same architectural foundation.

- Does a metadata-driven approach align with the long-term direction of Frappe Books?
- Are there plans for standardized extension points for custom apps?
- Which proposals would be suitable for upstream integration?
- What is the recommended way to customize dashboard cards, navigation, and reports without modifying the core frontend?
- Would it be preferable to introduce the extension points first and implement individual features afterward?

I would be happy to contribute focused pull requests if these proposals align with the project's roadmap. My intention is not to maintain a separate frontend fork indefinitely, but to contribute toward making Frappe Books a more flexible, maintainable, mobile-first platform for real-world small businesses.

Thank you for your work on Frappe Books!
