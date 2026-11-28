# 12. Individual Team Member Contributions

## 1. Workload Distribution Overview

To ensure equal responsibility, the project's **8 core features** were divided equally among all four team members—assigning **2 features per member** across the entire software development lifecycle (requirements gathering, system design, frontend UI, backend coding, automated unit testing, and documentation).

| Team Member | Student ID | Assigned Features & User Stories | Git Branch | Primary Contributions |
| :--- | :--- | :--- | :--- | :--- |
| **Tahmina Aktar Neha** | `2220592` | **F1:** Item Catalog (`US-01A`–`01C`)<br>**F2:** Warehouses & Suppliers (`US-02A`–`02C`) | `feature/member1-catalog` | Requirements Analysis, Catalog & Entity Modeling, DAL Repositories, Git Repository Setup |
| **Maksuratun Rashmi** | `2220871` | **F3:** Stock Receiving (`US-03`)<br>**F4:** Stock Overview & Batch View (`US-04` + Shared Auth) | `feature/member2-stock-auth` | User Authentication & RBAC, Batch Lifecycle State Modeling, Sprint Retrospectives |
| **Maimuna Akter Tripty** | `2221582` | **F5:** Usage & Wastage Logging (`US-05A`, `05B`)<br>**F6:** FIFO/FEFO Suggestion Engine (`US-06`) | `feature/member3-usage-fifo` | Algorithmic Optimization, UI Heuristics & Modals, Coding Standards (ESLint), Boundary Testing |
| **Mehnaj Akter** | `2222624` | **F7:** Distributor Orders & Dispatch (`US-07A`–`07F`)<br>**F8:** Low Stock & Expiry Alerts (`US-08A`, `08B`) | `feature/member4-orders-alerts` | Multi-role Order Workflows, Alert Engine, TDD Test Metrics & CI/CD Pipeline Automation |

---

## 2. Detailed Member Contributions

### Member 1: Tahmina Aktar Neha (`2220592`)
* **Assigned Role:** Database & Entity Architect / Catalog Module Lead
* **Assigned Features:** Feature 1 (Item Catalog Management) & Feature 2 (Warehouse and Supplier Management)
* **Assigned Git Branch:** `feature/member1-catalog`

#### 1. Requirements Analysis & SRS/SDS Preparation
* Classified farm products into two primary categories during system analysis:
  * **Perishable Fresh Produce:** Fruits, vegetables, and short-shelf-life goods.
  * **Long-Season Supplies:** Seeds, fertilizers, and agricultural tools.
* Authored acceptance criteria and testing goals for adding, updating, and sorting items (`US-01A`, `US-01B`, `US-01C`), as well as tracking warehouse capacity, temperature controls, and supplier directories (`US-02A`, `US-02B`, `US-02C`).
* Established core data integrity rules ensuring unique item names and positive stock quantities (`> 0`).

#### 2. System Design & Architectural Modeling
* Created **State Transition Diagrams** for Item and Supplier lifecycles (`Active`, `Inactive`, `Archived`).
* Modeled **Data Flow Diagrams (DFD Level-0 and Level-1)** illustrating catalog data movement between Farm Managers, API routes, and database storage.

#### 3. UI Design & Frontend Implementation
* Built the **Item Catalog Management Screen** (`#item-catalog-sec`) and **Warehouse & Supplier Directory Screen** (`#warehouse-supplier-sec`).
* Implemented real-time search and category filtering in `public/js/catalog.js` to sort items by perishability and climate control.
* Applied **Nielsen's Usability Heuristics**, specifically *Error Prevention* via field-level format validation (Heuristic #5) and *Help and Documentation* via contextual field tooltips (Heuristic #10).

#### 4. Backend Implementation (Coding)
* **HTTP Controllers:** `itemController.js`, `warehouseController.js`, and `supplierController.js`.
* **Business Logic Services:** `itemService.js`, `warehouseService.js`, and `supplierService.js` (duplicate prevention and input sanitization).
* **Data Access Layer (DAL):** `itemRepository.js`, `warehouseRepository.js`, and `supplierRepository.js`.

#### 5. Testing & Quality Assurance
* Wrote automated unit tests in `tests/unit/catalogService.test.js` covering valid entity creation, boundary values (zero/negative numbers), duplicate SKU checks, and category queries.
* Verified a **100% pass rate** across all catalog test suites under Jest.

#### 6. Documentation & Git Process
* Initialized the team GitHub repository, configured branch protection rules, and authored the primary setup guide in `README.md`.
* Documented the core system architecture in `resources/Architecture_Section.md`.

---

### Member 2: Maksuratun Rashmi (`2220871`)
* **Assigned Role:** Security & Inventory Inflow Lead
* **Assigned Features:** Feature 3 (Stock Receiving), Feature 4 (Stock Overview & Batch View), and Shared Authentication
* **Assigned Git Branch:** `feature/member2-stock-auth`

#### 1. Requirements Analysis & SRS/SDS Preparation
* Defined user stories and acceptance criteria for `US-03` (Physical Stock Receiving with Automated Batch Code Generation) and `US-04` (Multi-Warehouse Stock Overview and Expiry Timeline).
* Specified **Role-Based Access Control (RBAC)** permissions for Farm Managers, Warehouse Officers, and Distributors.
* Established batch tracking validation rules, including chronological date checks (manufacturing date precedes receipt and expiry dates) and receipt token idempotency.

#### 2. System Design & Architectural Modeling
* Constructed the **Batch Lifecycle State Diagram** (`Received` $\rightarrow$ `Active Storage` $\rightarrow$ `Near Expiry` $\rightarrow$ `Expired / Depleted`).
* Created the **Sequence Diagram** for user authentication and session token generation.
* Modeled **DFD processes** detailing physical receipt inflows, supplier transaction logs, and warehouse balance updates.

#### 3. UI Design & Frontend Implementation
* Built a unified **Login & Role-Switching Screen** with clickable demo credentials for rapid evaluation.
* Implemented the **Stock Receiving Form Screen** (`#receive-stock-sec`) and **Stock Overview Screen** (`#stock-view-sec`) in `public/js/inventory.js`.
* Added dynamic batch status badges—**Fresh** (Green), **Near Expiry** (Yellow), and **Expired** (Red)—calculated against Bangladesh Standard Time (BST).

#### 4. Backend Implementation (Coding)
* **Shared Authentication System:** `authController.js`, `authService.js`, `userRepository.js`, and role-guard middleware (`middleware/auth.js`).
* **Controllers & Services:** Implemented stock endpoints in `src/controllers/stockController.js` and domain methods (`receiveStock`, `getStockOverview`) in `src/services/stockService.js` using atomic transactions in `src/dal/database.js`.
* **DAL Repositories:** `batchRepository.js` and `transactionRepository.js`.

#### 5. Testing & Quality Assurance
* Authored unit tests in `tests/unit/authService.test.js` and `tests/unit/stockService.test.js`.
* Verified security and operational edge cases, including unauthorized route access, invalid credentials, duplicate submission tokens, and negative quantities.

#### 6. Documentation & Git Process
* Authored Sprint 1 and Sprint 2 planning documents (`resources/Sprint_1_Planning.md` and `resources/Sprint_2_Planning.md`).
* Led sprint retrospective meetings, documented meeting minutes, and managed sprint task tracking.

---

### Member 3: Maimuna Akter Tripty (`2221582`)
* **Assigned Role:** Algorithms & Quality Standards Lead
* **Assigned Features:** Feature 5 (Usage & Wastage Logging) & Feature 6 (Algorithmic FIFO/FEFO Suggestion Engine)
* **Assigned Git Branch:** `feature/member3-usage-fifo`

#### 1. Requirements Analysis & SRS/SDS Preparation
* Defined detailed requirements for `US-05A` (Internal Farm Input Consumption), `US-05B` (Wastage and Spoilage Logging with Reason Tracking), and `US-06` (Intelligent Batch Dispatch Recommendations).
* Established stock rotation rules:
  * **FEFO (First-Expired, First-Out):** Prioritizes batches expiring soonest for perishables (fruits, vegetables) to minimize spoilage loss.
  * **FIFO (First-In, First-Out):** Prioritizes batches by earliest receipt date for non-perishables (seeds, fertilizers).
* Enforced safety constraints ensuring inventory balances never drop below zero and expired batches are strictly excluded from dispatch recommendations.

#### 2. System Design & Architectural Modeling
* Designed the **Algorithm Flowchart** for the Dynamic Batch Allocation Engine, including multi-batch split allocations and shortfall calculation logic.
* Modeled **DFD Level-1 processes** for input consumption, wastage logging, and dynamic dispatch suggestions.
* Created **Sequence Diagrams** mapping dispatch requests to the suggestion service and inventory balance updates.

#### 3. UI Design & Frontend Implementation
* Implemented **Record Usage** and **Record Spoilage/Wastage** modal interfaces in `public/js/inventory.js` featuring live remaining-balance previews.
* Designed the interactive **Batch Recommendation Breakdown Table** on the Dispatch Screen (`public/js/dispatch.js`), displaying suggested batch IDs, warehouse locations, and recommended quantities.
* Conducted and documented a complete **Nielsen's 10 Usability Heuristics** evaluation across all 10 system screens (`docs/UI_Design_and_Heuristics_Section.md`).

#### 4. Backend Implementation (Coding)
* **Rotation Engine (`src/services/suggestionService.js`):** Implemented `suggestBatchesForItem()` featuring automatic FEFO/FIFO switching, chronological sorting, and multi-batch quantity accumulation.
* **Inventory Reduction (`src/services/stockService.js`):** Implemented `recordUsage()` and `recordWastage()` with pre-deduction stock availability checks and atomic database updates.
* Added comprehensive **JSDoc** annotations across domain services to support automated API documentation generation (`npm run docs`).

#### 5. Testing & Quality Assurance
* Created unit tests in `tests/unit/suggestionService.test.js` and `tests/unit/stockService.test.js` (Features 5 & 6).
* Validated complex algorithmic edge cases: exact single-batch fulfillment, multi-batch split allocations, insufficient stock shortfall handling, and complete exclusion of expired batches.

#### 6. Documentation & Git Process
* Authored the team's **Coding Standards and Guidelines** (`docs/Coding_Standards_and_Guidelines.md`), codifying ESLint 9 rules, naming conventions, and code examples.
* Enforced repository-wide code style consistency, achieving **zero ESLint errors** across the codebase.

---

### Member 4: Mehnaj Akter (`2222624`)
* **Assigned Role:** Workflows & Automated Testing / CI/CD Lead
* **Assigned Features:** Feature 7 (Distributor Orders & Dispatch) & Feature 8 (Low Stock & Expiry Alert System)
* **Assigned Git Branch:** `feature/member4-orders-alerts`

#### 1. Requirements Analysis & SRS/SDS Preparation
* Authored detailed requirements and acceptance criteria for `US-07A` through `US-07F` (Distributor Order Placement, Manager Approval/Rejection, Officer Dispatch, and Order Cancellation).
* Specified requirements for `US-08A` and `US-08B` (Automated Low Stock Threshold Alarms and Critical Expiry Window Warnings).
* Defined strict order state machine rules (`Pending` $\rightarrow$ `Approved` $\rightarrow$ `Dispatched`), prohibiting invalid transitions such as dispatching unapproved or rejected orders.

#### 2. System Design & Architectural Modeling
* Designed the complete **Order State Transition Diagram** incorporating role authorizations, state validations, and terminal states.
* Modeled the **Alert Generation Engine Architecture**, mapping real-time inventory scans that compare remaining batch quantities against minimum item thresholds.
* Created the **Use Case Diagram** covering Distributor ordering and Warehouse Officer dispatch workflows.

#### 3. UI Design & Frontend Implementation
* Built the **Distributor Order Portal Screen** (`public/js/distributor.js`) enabling distributors to create item orders, view real-time unit pricing, and track order history.
* Implemented the **Farm Manager Order Review Screen** and **Warehouse Officer Order Dispatch Screen** (`public/js/dispatch.js`).
* Developed the dynamic **Notification Badge and Alert Modal System** (`public/js/alerts.js`) with live counters that update automatically upon stock consumption.

#### 4. Backend Implementation (Coding)
* **HTTP Controllers:** `src/controllers/orderController.js` and `src/controllers/alertController.js`.
* **Domain Services:** `src/services/orderService.js` (order lifecycle management, role checks, atomic dispatch deductions) and `src/services/alertService.js` (threshold evaluations and expiry proximity calculations).
* **DAL Repository:** `src/dal/orderRepository.js` for order persistence.

#### 5. Testing & Quality Assurance
* Implemented unit tests in `tests/unit/orderService.test.js` and `tests/unit/alertService.test.js`.
* Verified critical edge cases, including unauthorized approval attempts by non-managers, dispatching against empty stock, double-dispatch prevention, and threshold boundary calculations.
* Monitored full-suite execution, confirming **111 unit tests passing at a 100% success rate**.

#### 6. Documentation & Git Process
* Authored the **CI/CD Pipeline Report** (`resources/CICD_Report.md`) and **Test-Driven Development (TDD) Report** (`resources/TDD_Report.md`).
* Configured **GitHub Actions** CI workflows (`.github/workflows/ci.yml`) to automatically run test suites on every pull request across **Node.js v18 and v20**.