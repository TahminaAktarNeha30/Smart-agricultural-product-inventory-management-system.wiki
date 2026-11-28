# 1. Software Requirements Specification (SRS)

Farms handle many types of agricultural products and inputs, which include vegetables, grains, milk, eggs, fish, meat, seeds, fertilizers and animal feed. Each item may have different storage needs, units and expiry dates. In the traditional system, records are kept in notebooks or separate spreadsheets. It can be difficult to know how much stock is available and where it is stored, because records can go missing and numbers can differ from the actual stock.

Our project, the Smart Agricultural Product Inventory Management System, will keep these records in one place so they are easier to access. It will support stock receiving, batch tracking, usage and wastage recording and distributor orders. It will also show low-stock and expiry alerts. FIFO and FEFO suggestions will help warehouse officers select suitable batches for dispatch.

## 1.1 Purpose

The purpose of the Smart Agricultural Product Inventory Management System is to provide a centralized web-based platform for managing agricultural inventory efficiently and accurately. The system is designed to help farmers and farms maintain organized records of agricultural inputs and finished products, monitor stock quantities and warehouse locations, track batches and expiry dates, and record stock receiving, usage, wastage and distribution.

The system aims to reduce inventory errors, minimize product wastage, prevent the dispatch of expired products and help users identify low-stock items and products approaching their expiry dates. It will support Farm Managers, Warehouse Officers and Distributors by providing access to functions according to their role, along with information relevant to their responsibilities.

This Software Requirements Specification (SRS) defines the system's scope, intended users, functional requirements and non-functional requirements. It will serve as a reference for the project team during system design, development and testing and this will help the faculty supervisor evaluate whether the developed system meets the agreed requirements.

## 1.2 Intended Audience

This SRS is intended for the following audiences:

- **Project Team Members:** To understand the agreed requirements, divide development tasks and implement the system's features consistently.
- **Faculty Supervisor:** To review the project scope, evaluate the requirements and ensure that the proposed system meets the project's objectives.
- **Testers:** To prepare test cases from the user stories and acceptance criteria and verify that the system behaves as expected.
- **Farm and Warehouse Representatives:** To review the proposed functions and confirm that the system supports their inventory management activities.
- **Future Maintainers:** To understand the system's requirements when correcting errors, updating features or making changes after development.

## 1.3 Intended Use

This SRS will serve as the primary reference for designing, developing, testing and evaluating the Smart Agricultural Product Inventory Management System. Developers will use it to understand the expected behavior of each feature, user role and stock-management process. Testers will use the functional requirements as user stories and acceptance criteria to verify successful operations and invalid inputs. The faculty supervisor and relevant stakeholders will use the document to review the project's scope and determine whether the proposed system meets its intended objectives.

The project team will also use this SRS to prepare consistent use case diagrams, use case narratives, state diagrams and data flow diagrams. Any approved change to a requirement should be reflected in the relevant sections and related diagrams to maintain consistency throughout the project.

## 1.4 Product Scope

The Smart Agricultural Product Inventory Management System is a web-based application designed to manage agricultural inventory from receiving to distribution. It will maintain centralized records of farming inputs such as seeds, fertilizers, pesticides and animal feed as well as finished products such as crops, fruits, vegetables, milk, eggs, fish and meat.

The system will provide three user roles:

1. Farm Manager
2. Warehouse Officer
3. Distributor.

Each role will have access to functions according to their responsibilities.

The system will support the following core features which are:

1. Item catalog management.
2. Warehouse and supplier management.
3. Stock received from suppliers or farm production.
4. Stock levels and batch view.
5. Usage and wastage recording.
6. FIFO and FEFO batch suggestions.
7. Distributor orders and dispatch.
8. Low-stock and expiry alerts.

Login and logout is a default function of the system. Every user must log in with an assigned account before using the system, and the system shows only the functions allowed for that user's role. The system also has a simple role-based home page (dashboard) that shows a short summary and shortcuts to the user's main tasks.

User account creation and management, stock transfers between warehouses, offline stock entry and synchronization, automated unit conversion, delivery route planning, thorough cultivation planning and animal health management are all outside the project's purview. Physical sensor integration is not necessary for any of the core features.

"Batches" will be used to record stock that is received from farms or suppliers. Every batch will have a distinct number, quantity, warehouse name, date of receipt, and, if relevant, an expiration date. Stock that arrived earlier will be given priority under the FIFO (First-In, First-Out) method, whereas items with the earliest expiration dates will be given priority under the FEFO (First-Expired, First-Out) method. Batches that have expired will no longer be shipped.

This system's goals are to keep accurate stock records, make information about stock quantities and batches easily accessible, cut down on waste, and help with prompt action when product shortages occur or expiration dates draw near.

User account creation and management, stock transfers between warehouses, offline stock entry and synchronization, automated unit conversion, delivery route planning, detailed cultivation planning, and animal health management are outside the project scope. No physical sensor integration is required for the eight core features. Login and logout remain included as default system functions.

## 1.5 Definitions and Risks

The following terms are used throughout this Software Requirements Specification (SRS) to ensure that all project team members and stakeholders have a consistent understanding of the system.

- **Inventory:** The agricultural inputs and finished products recorded and managed by the system.
- **Batch:** A quantity of an item received or produced at a particular time and tracked using a unique identifier, quantity, receiving date, warehouse and expiry date where applicable.
- **FIFO (First-In First-Out):** A stock rotation method that gives priority to batches received earlier.
- **FEFO (First-Expired First-Out):** A stock rotation method that gives priority to batches with earlier expiry dates..
- **Wastage:** Stock recorded as lost or discarded and deducted from the available quantity.
- **Low-Stock Alert:** Whenever the total usable stock of an item has fallen below its defined minimum stock level it will notify the system.
- **Expiry Alert:** It's an alert indicating that a batch is approaching its expiry date or has already expired.
- **Risk:**An event or condition that could negatively affect inventory accuracy, product quality, or the availability of saved records.

### Identified Project Risks

The main risks identified for the Smart Agricultural Product Inventory Management System are:

1. **Incorrect Stock Entries:** Incorrect quantities entered during stock receiving, usage, wastage, or dispatch may cause inaccurate inventory records. This risk will be reduced through input validation and clear confirmation messages.
2. **Expired Product Dispatch:** Expired products may be dispatched by mistake. This risk will be reduced by checking batch expiry dates and preventing expired batches from being dispatched.
3. **Duplicate Stock Updates:** Repeated submissions may cause stock quantities to be updated more than once. This risk will be reduced by preventing duplicate transaction processing and ensuring that stock updates are completed consistently.
4. **Loss of Saved Records:** System failures may result in the loss of saved inventory or transaction records. This risk will be reduced through regular backups and record recovery procedures.

# 2. Overall Discussion

## 2.1 User Classes And Characteristics

The system will support three user roles which are-

- **Farm Manager:** Maintains the item catalog, warehouse records and supplier details. Reviews stock levels, low-stock alerts, expiry alerts and recorded wastage. Needs to understand the farm's products and basic storage requirements.
- **Warehouse Officer:** Handles daily stock operations including receiving stock, viewing batches, recording usage and wastage, reviewing distributor orders and confirming dispatch using suitable batches. Needs basic computer skills and familiarity with stock quantities and units.
- **Distributor:** Views available finished products and selling prices, places orders and tracks order status using the order number and phone number provided when placing the order. Cannot use internal stock management functions.

All three roles log in with an assigned account (see Login and Logout under Section 3.1).

## 2.2 User Needs

- **Farm Manager needs:** A clear view of stock levels, low-stock items, approaching expiry dates and recorded wastage. The Farm Manager also needs consistent item, warehouse and supplier information to review daily operations.
- **Warehouse Officer needs:** An easy way to record stock receiving, find the quantity available in each batch and warehouse, record usage and wastage and process distributor orders. The system should show clear messages when a quantity is invalid, stock is insufficient or a batch is expired. FIFO and FEFO suggestions should help the officer select suitable batches for dispatch.
- **Distributor needs:** A list of available finished products with selling prices, a way to place orders by providing a name and phone number and a way to track an order using the order number and phone number without relying on phone calls for every update.

## 2.3 Operating Environment

The system will operate as a web based application hosted centrally and accessed through desktop or laptop browsers. The user interface will be in English and a network connection will be required.The main workflows will be tested in Google Chrome and Microsoft Edge. The final hosting arrangement will be selected during implementation. No physical sensor device is required for the eight core features.

## 2.4 Constraints

The Smart Agricultural Product Inventory Management System will operate within the following constraints:

1. **Platform:** The system will be a web application designed for desktop and laptop browsers.
2. **Network:** A working network connection will be required to access the system. Offline stock entry and automatic synchronization will not be supported.
3. **Project Scope:** The system will be limited to the eight agreed features and the default login and logout function. Additional features will remain outside the current project scope.
4. **Inventory Units:** Each item will use one fixed stock unit, and automatic unit conversion will not be supported.
5. **Stock Integrity:** Stock quantities must not become negative, and duplicate confirmed transactions must not repeat their effects.
6. **Expiry Management:** Expired stock must be excluded from dispatch and blocked from normal usage while remaining available for wastage recording.
7. **Order Dispatch:** Multi-line orders must be dispatched completely or not at all. Partial dispatch will not be supported.
8. **Project Limitations:** Delivery route planning, in-transit tracking, and detailed reports are outside the current scope. The role-based home page provides only a brief summary and shortcuts to the user's main tasks.
9. **Hardware:** Physical sensor integration will not be included in the eight core features.

## 2.5 Assumptions

The requirements of the system are based on the following assumptions:

1. Users will have access to a working network connection and a compatible desktop or laptop browser.
2. Farm Managers, Warehouse Officers and Distributors will log in with accounts prepared for them and will use the functions allowed for their role. Creating and managing user accounts is not part of the system.
3. Users will provide accurate item details, stock quantities, warehouse locations, receiving dates, and expiry dates where applicable.
4. Farm and warehouse staff will record stock receipts, usage, wastage and dispatches in the system promptly.
5. Each item will have a defined unit and minimum stock level. The applicable FIFO or FEFO rule will be used to guide batch selection.
6. Users will record valid expiry dates for batches that require them. The system will rely on these records and will not independently verify the physical quality of products.
7. The farm will maintain the inventory information needed by the system, including details of stock received from suppliers and the farm's own production.
8. The project will have access to the hosting and database facilities needed to operate the application.
9. Distributors will provide their name and phone number when placing an order and will use their order number and phone number to track that order.
10. Placing or approving an order will not reserve stock. Available quantities will be checked again before dispatch is confirmed.

If any assumption proves incorrect, the project team may need to review the affected requirements and implementation decisions.

# 3. Requirements

## 3.1 Functional Requirements

### Feature 1: Item Catalog

#### US-01A: Add an Item (Must)

**User Story:**

As a Farm Manager, I want to add new items with complete details, so that staff can use consistent information when managing stock.

**Conversation:**

- Which items are inputs and which are finished products?
- Which items require expiry dates?
- Who sets selling prices and rotation rules?

**Confirmation:**

- Given I enter an item's name, category, type, unit, storage requirements, packaging details, minimum stock level, and FIFO or FEFO rule, when I save, then the item appears in the catalog and relevant selection lists.
- Given I leave the unit empty, when I try to save, then the system rejects the item and highlights the missing unit.
- Given the item is a finished product, when I save without a selling price or with a negative selling price, then the system rejects the item.
- Given the item is perishable or uses FEFO, when I save it, then expiry dates are required for its batches.
- Given an item with the same name and category already exists, when I try to add it again, then the system warns me and does not create a duplicate.

#### US-01B: Edit an Item (Must)

**User Story:**

As a Farm Manager, I want to update item details, so that prices, minimum stock levels, and stock-rotation rules remain accurate.

**Conversation:**

- Which fields may change after transactions exist?
- Should earlier orders be affected by a price change?

**Confirmation:**

- Given an item exists, when I save valid changes, then the updated details appear in the catalog.
- Given an item already has transactions, when I try to change its stock unit, then the system blocks the change to preserve the meaning of previous quantities.
- Given I change an item's selling price, when I view an earlier order for that item, then the order still shows the original price.

#### US-01C: Deactivate an Item (Must)

**User Story:**

As a Farm Manager, I want to deactivate discontinued items, so that staff cannot select them for new transactions.

**Conversation:**

- What happens if the item still has stock?
- Should historical records remain visible?

**Confirmation:**

- Given an item has zero stock and no Placed or Approved orders, when I deactivate it, then it is removed from new transaction selections while its history remains available.
- Given an item has remaining stock or an open order, when I try to deactivate it, then the system blocks the action and explains why.
- Given an item is inactive, when the Farm Manager reactivates it, then it becomes active and available for applicable new transactions again, while its previous records remain unchanged.

### Feature 2: Warehouses and Suppliers

#### US-02A: Maintain Warehouse Records (Must)

**User Story:**

As a Farm Manager, I want to maintain warehouse details, so that stock can be linked to an identifiable storage location.

**Conversation:**

- Should a warehouse have a storage type?
- Is automatic capacity checking needed?
- What happens to a warehouse that still holds stock?

**Confirmation:**

- Given I enter a warehouse name, location, and storage type, when I save, then the warehouse becomes available for stock receiving.
- Given a warehouse contains stock, when I try to deactivate it, then the system blocks the action until its stock balance becomes zero.
- Given a warehouse has zero stock, when I deactivate it, then it cannot be selected for new transactions, but its previous records remain available.

#### US-02B: Maintain Supplier Records (Must)

**User Story:**

As a Farm Manager, I want to maintain supplier details, so that incoming purchases have a clear source.

**Conversation:**

- Which contact details should be recorded?
- Can one supplier provide several items?

**Confirmation:**

- Given I enter a supplier's name, phone number, address, and supplied items, when I save, then the supplier appears in the supplier list.
- Given a supplier exists, when I search by name, then the system displays matching suppliers and their recorded details.

#### US-02C: Deactivate a Supplier (Must)

**User Story:**

As a Farm Manager, I want to deactivate suppliers we no longer purchase from, so that staff do not select them by mistake while previous receipts remain recorded.

**Conversation:**

- Can a supplier be reactivated later?
- Should earlier receipts still show the supplier name?

**Confirmation:**

- Given a supplier is active, when I deactivate it, then it no longer appears in the supplier selection list for new receipts.
- Given a supplier is inactive, when I create a new purchase receipt, then I cannot select that supplier, but earlier receipts remain unchanged.
- Given a supplier is inactive, when I reactivate it, then it becomes available for new receipts again.

### Feature 3: Stock Receiving

#### US-03: Receive Stock (Must)

**User Story:**

As a Warehouse Officer, I want to record incoming stock as separate batches, so that each lot can be tracked individually.

**Conversation:**

- Is the stock purchased or produced on the farm?
- Which dates are required for each item?
- How should separate deliveries be recorded?

**Confirmation:**

- Given an active item and warehouse exist, when I confirm a valid receipt of 200 kg of tomatoes with a receiving date, then the system creates a unique batch and increases the warehouse stock by 200 kg.
- Given two separate deliveries of the same item are received, when I confirm both receipts, then each delivery creates its own unique batch.
- Given the stock source is a supplier purchase, when I confirm the receipt, then an active supplier must be selected.
- Given the stock source is farm production or harvest, when I confirm the receipt, then a supplier is not required, and the farm source description and production or harvest date are recorded.
- Given an item requires expiry tracking, when its expiry date is missing or earlier than the receiving date, then the system rejects the receipt.
- Given the receipt quantity is zero or negative, when I confirm the receipt, then the system rejects it and stock remains unchanged.
- Given a receipt has already been confirmed, when the same confirmation is submitted again, then the system does not create another batch or increase stock again.

### Feature 4: Stock Levels and Batch View

#### US-04: View Stock (Must)

**User Story:**

As a Warehouse Officer or Farm Manager, I want to view stock by item, batch, and warehouse, so that I know what is available and where it is stored.

**Conversation:**

- Should empty batches be hidden by default?
- How should expired stock be shown?

**Confirmation:**

- Given tomato batches T01 and T02 contain 200 kg and 150 kg, when I view tomato stock, then both batches and a total of 350 kg are displayed.
- Given stock exists in several warehouses, when I filter by Warehouse A, then only stock stored in Warehouse A is displayed.
- Given a batch is expired, when I view stock, then its remaining quantity is displayed with an "Expired" label and excluded from dispatchable stock.
- Given a batch has zero remaining quantity, when I view stock, then it is hidden by default.
- Given a batch has zero remaining quantity, when I enable the empty-batch filter, then I can view its historical record.

### Feature 5: Usage and Wastage

#### US-05A: Record Input Usage (Must)

**User Story:**

As a Warehouse Officer, I want to record farming inputs used, so that the remaining stock reflects actual usage.

**Conversation:**

- What information explains the purpose of usage?
- Can expired inputs be issued for normal use?

**Confirmation:**

- Given a usable feed batch contains 100 kg, when I record 20 kg as used with a date and purpose, then the balance becomes 80 kg and a usage record is saved.
- Given only 100 kg is available, when I try to record 150 kg as used, then the system rejects the request and the balance remains 100 kg.
- Given a batch is expired, when I try to issue it for normal usage, then the system blocks the action.
- Given an item is a finished product, when I open the usage form, then the item is not offered because this function is for farming inputs only.

#### US-05B: Record Wastage (Must)

**User Story:**

As a Warehouse Officer, I want to record spoiled, expired, or damaged stock, so that losses are visible and stock records remain accurate.

**Conversation:**

- Which wastage reasons should be available?
- Is approval needed for large write-offs?

**Confirmation:**

- Given a batch contains 40 kg, when I record 5 kg as spoiled and provide a reason, then 35 kg remains, and the wastage record includes the officer, batch, warehouse, date, quantity, and reason.
- Given I do not enter a wastage reason, when I submit the record, then the system asks me to select a reason—spoilage, expiry, damage, or other—and stock remains unchanged.
- Given the wastage quantity exceeds the remaining stock, when I submit the record, then the system rejects it.
- Given a batch is expired but still physically held, when I record its remaining quantity as wastage, then its balance decreases without creating a sale.
- Given a usage or wastage transaction has already been confirmed, when I repeat the confirmation, then the system does not deduct the quantity again.
- Given I record a large quantity as wastage, when I submit it, then no separate approval step is required.

### Feature 6: FIFO/FEFO Suggestion

#### US-06: Select Suitable Batches (Must)

**User Story:**

As a Warehouse Officer, I want the system to suggest suitable batches for dispatch, so that older or sooner-expiring stock is used first.

**Conversation:**

- What happens when one batch cannot fill an order?
- How should equal dates be handled?
- Can an officer choose another eligible batch?

**Confirmation:**

- Given an item uses FIFO, when I prepare a dispatch, then eligible batches are suggested in receiving-date order, with the oldest received first.
- Given two eligible batches have the same receiving date under FIFO, when suggestions are prepared, then they are ordered by batch ID.
- Given an item uses FEFO and batch M01 expires before batch M02, when I prepare a dispatch, then M01 is suggested before M02.
- Given two batches have the same expiry date under FEFO, when suggestions are prepared, then the batch received earlier is suggested first; any remaining tie is resolved by batch ID.
- Given the first eligible batch contains 20 litres and the order requires 30 litres, when another eligible batch has sufficient stock, then the system allocates 20 litres from the first batch and 10 litres from the next, showing each batch, warehouse, and quantity.
- Given a batch is expired or has no remaining stock, when I prepare a dispatch, then the batch cannot be allocated.
- Given I manually select a different batch, when I confirm the selection, then the system still checks expiry and available quantity before allowing dispatch.

### Feature 7: Distributor Orders and Dispatch

#### US-7A: View Available Products (Must)

**User Story:**

As a Distributor, I want to view available products and their selling prices, so that I can decide what to order.

**Conversation:**

- Should farming inputs be visible to distributors?
- Which stock quantity should be displayed?

**Confirmation:**

- Given I am logged in as a Distributor, when I open the available products page, then the system displays active finished products with usable stock, their selling prices, stock units, and available quantities.
- Given an item is a farming input or is inactive, when I view available products, then that item is not offered for ordering.
- Given a batch is expired or has no remaining stock, when available product quantities are calculated, then that batch does not contribute to the usable quantity.

#### US-7B: Place an Order (Must)

**User Story:**

As a Distributor, I want to order available products at the current selling price, so that I can obtain the supplies I need without contacting the farm by phone.

**Conversation:**

- When should the selling price be fixed?
- Does placing an order reserve stock?
- Can one order contain several products?

**Confirmation:**

- Given 50 litres of milk are available, when I order 30 litres at BDT 60 per litre, then the system creates an order with status Placed and a total of BDT 1,800, while stock remains unchanged because placing an order does not reserve stock.
- Given I submit an order containing one or more products, when the order is accepted, then the current selling price is saved with each order line, and later catalog price changes do not change that order's prices.
- Given only 50 litres are available, when I request 60 litres, then the system rejects the submission and shows the current available quantity.
- Given I enter a zero or negative quantity, when I submit the order, then the system rejects it.

#### US-7C: Review an Order (Must)

**User Story:**

As a Warehouse Officer, I want to approve or reject placed orders, so that valid requests can proceed to dispatch and distributors are informed of the decision.

**Conversation:**

- Is a reason required when an order is rejected?
- Can the Distributor see the reason for a rejection?
- Does approving an order reserve or deduct stock?

**Confirmation:**

- Given an order has status Placed, when I approve it, then its status becomes Approved and stock is neither deducted nor reserved.
- Given an order has status Placed, when I reject it with a reason, then its status becomes Rejected and the Distributor can view the reason.
- Given I try to reject an order without providing a reason, when I submit the decision, then the system asks for a reason and the order remains Placed.

#### US-7D: Dispatch an Order (Must)

**User Story:**

As a Warehouse Officer, I want to confirm order dispatch, so that outgoing quantities and remaining stock are accurate.

**Conversation:**

- Should partial dispatch be allowed?
- What happens if stock decreases after approval?

**Confirmation:**

- Given an Approved order has sufficient eligible stock for all its lines, when I confirm valid batch allocations, then the system deducts the quantities once, changes the order to Dispatched, and records the officer, date, batches, and sales amount using the saved order prices.
- Given an order is not Approved, when I attempt dispatch, then the system blocks the action.
- Given stock is insufficient or an allocated batch is expired, when I confirm dispatch, then no stock is deducted, the order remains Approved, and the system explains the problem.
- Given an order is already Dispatched, when I repeat the confirmation, then no additional stock is deducted.
- Given any line of a multi-line order cannot be fulfilled, when I confirm dispatch, then the entire dispatch is blocked without partial deductions.

#### US-7E: Track My Orders (Must)

**User Story:**

As a Distributor, I want to track my order using my order number and phone number, so that I can check the current status of my order.

**Conversation:**

- Which statuses should be shown?
- Should the rejection reason be visible?

**Confirmation:**

- Given I enter the correct order number and matching phone number, when I request the order status, then the system displays the matching order and its current status.
- If I enter an incorrect order number or a phone number that does not match the order, when I request the order status, then the system displays an error message and does not reveal the order details.

#### US-7F: Cancel My Order (Must)

**User Story:**

As a Distributor, I want to cancel an order before it is dispatched, so that I am not committed to goods I no longer need.

**Conversation:**

- Can an order be cancelled after approval?
- Should returns be included in this version?

**Confirmation:**

- Given my order is Placed or Approved, when I confirm cancellation before dispatch, then its status becomes Cancelled and stock remains unchanged.
- Given my order is Dispatched, when I try to cancel it, then the system blocks cancellation.
- Given my order is Rejected or already Cancelled, when I try to cancel it, then the system blocks the action.

### Feature 8: Alerts

#### US-8A: View Low-Stock Alerts (Must)

**User Story:**

As a Farm Manager or Warehouse Officer, I want the system to alert me when a product's stock falls below its minimum stock level, so that I can arrange to replenish the stock.

**Conversation:**

- Should low stock be checked across all warehouses?
- Who should see the alerts?

**Confirmation:**

- Given an item's minimum stock level is 20 kg and its total usable stock across all warehouses is 15 kg, when I open the Alerts page, then the system displays a Low Stock alert for that item.
- Given usable stock reaches or exceeds the minimum stock level, when I refresh the Alerts page, then the item no longer has an active Low Stock alert.
- Given I am a Distributor, when I try to open the Alerts page, then the system denies access.

#### US-8B: View Expiry Alerts (Must)

**User Story:**

As a Farm Manager or Warehouse Officer, I want the system to alert me when a product batch is nearing its expiry date, so that I can take action before the product expires.

**Conversation:**

- What alert period should the first version use?
- When does a batch expire?

**Confirmation:**

- Given a batch has remaining stock and its expiry date is between today and three calendar days ahead, using the Bangladesh local date, when I open the Alerts page, then the system displays an Expiring Soon alert showing the item, batch, warehouse, quantity, and expiry date.
- Given a batch's expiry date is today and the day has not ended, when the system checks its status, then the batch is marked Expiring Soon rather than Expired.
- Given today's date is later than the batch's expiry date, when the system checks alerts, then the batch is marked Expired and excluded from normal usage and dispatch.
- Given a batch has zero remaining stock, when the system checks alerts, then no active expiry alert is displayed for that batch.
- Given alerts exist, when users use the system, then alerts appear within the application only; SMS and email alerts are not included.

### Feature 9: Default Function: Login and Logout

#### US-09A: Log In (Must)

**User Story:**

As a Farm Manager, Warehouse Officer or Distributor, I want to log in with my username and password, so that I can use only the functions allowed for my role.

**Conversation:**

- Which roles can log in?
- What should happen after a failed login?
- Should a user who is not logged in see any stock data?

**Confirmation:**

- Given I enter a correct username and password, when I log in, then the system opens the application and shows the menu and functions allowed for my role.
- If I enter a wrong username or password, when I log in, then the system shows "Invalid username or password." and does not log me in. The same message is shown for an unknown username and a wrong password.
- Given I leave the username or password empty, when I log in, then the system asks for both fields.
- Given I am not logged in, when I try to use any system function other than login, then the system denies access and asks me to log in.

#### US-09B: Log Out (Must)

**User Story:**

As a logged-in user, I want to log out, so that nobody else can use my session.

**Conversation:**

- Should the session end automatically after some time?

**Confirmation:**

- Given I am logged in, when I log out, then my session ends and I must log in again to use the system.
- Given my session has expired, when I try to use a function, then the system asks me to log in again.

## 3.2 Non Functional Requirements

Non-functional requirements describe how well the Smart Agricultural Product Inventory Management System should perform and how securely, reliably and consistently it should operate. These requirements define measurable conditions that will guide system development and testing.

### NFR-01: Page Response Time

Under a test load of 10 concurrent users, 500 items and 5,000 stock-movement records, at least 95 out of 100 measured requests for the first page of a stock list shall complete within 3 seconds. Testing shall use a stable network connection and the test environment shall be recorded.

### NFR-02: Quantity Validation

All stock-changing quantities shall be positive. Usage, wastage and dispatch shall not reduce a batch's warehouse balance below zero. Invalid submissions shall leave stock unchanged and identify the problem.

### NFR-03: Expired Stock Restrictions

Expired batches shall not be dispatched or used for normal operations. However ,expired stock shall remain visible in the system so that users can record wastage. The system shall validate expiry according to the rule defined in the expiry-alert user story.

### NFR-04: Complete Stock Transactions

Related changes within a confirmed transaction shall succeed together or remain unchanged together. For example, an order containing several lines shall not deduct any stock unless all required deductions and the order-status update can be completed. If any line cannot be fulfilled, no stock deduction shall be saved and the order shall remain Approved. This means orders are not partially dispatched.

### NFR-05: Duplicate and Concurrent Requests

Submitting the same confirmed receipt, usage, wastage or dispatch again shall not repeat its stock effect. If two officers try to use the same remaining stock at the same time then the system shall recheck availability before saving. Only transactions that can be fulfilled without creating a negative stock balance shall succeed.

### NFR-06: Clear Forms and Messages

The system shall clearly identify required fields, display quantity units beside quantity fields and provide clear validation messages when information is missing or invalid. If a submission fails , then the system shall preserve all valid entries so that users do not need to enter the information again.

### NFR-07: Task Completion

The system shall allow a Farm Manager to add an item and find its stock, a Warehouse Officer to record a receipt and usage and a Distributor to place an order and check its status. The usability of the system shall be evaluated by testing whether users can complete these three tasks efficiently.

### NFR-08: Confirmation and Saved Records

The system shall display a success message only after the requested data has been saved successfully. Saved transactions shall remain available after the page is refreshed or the application is restarted. If saving fails, the system shall display an appropriate error message and shall not report the operation as successful.

### NFR-09: Backup and Recovery

During active use, a backup of saved application data shall be created at least once every 24 hours. Access to backups shall be restricted to authorized maintainers. Before the final demonstration, the team shall restore a backup into a separate test environment and verify that item records, warehouse and supplier records, batch balances, orders and stock transactions are preserved. The backup date and restoration result shall be recorded.

### NFR-10: Consistent Records

Each item, warehouse, supplier, batch, order, and stock transaction shall have a unique identifier. Each transaction shall record the responsible officer's name and the date and time of the action. Historical records shall preserve the unit and price information used at the time of the transaction. Records referenced by previous transactions shall not be permanently deleted through normal system functions.

### NFR-11: Browser Compatibility

The main workflows shall work in the versions of Google Chrome and Microsoft Edge used for acceptance testing. The exact browser versions shall be recorded. At a desktop viewport of 1366 by 768 pixels, navigation, form controls and action buttons shall remain usable without overlapping. Wide tables may use horizontal scrolling.

### NFR-12: Secure Access

Passwords shall not be stored as plain text. Every function other than login shall require a logged-in user, and the allowed role shall be checked by the server for each request, not only hidden in the menu.