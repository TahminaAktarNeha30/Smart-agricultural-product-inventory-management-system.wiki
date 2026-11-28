# 2. Software Design Specification (SDS)

This part explains the three main models of the Smart Agricultural Product Inventory Management System:

1. Use Case Diagram
2. State Diagrams
3. Context-Level Data Flow Diagram (DFD Level 0)

These models show what the system does, how its records change over time and how information moves between the system and its users so perishable farm products can be managed smoothly.

## 2.1 Use Case Diagram

**https://drive.google.com/file/d/1B4c6RShEWzUk_FFZqj-VybcAV9EV0gwa/view?usp=drive_link**

Again the Warehouse Officer handles all the daily stock tasks, including receiving new stock, recording usage and wastage, reviewing incoming orders, and dispatching shipments. Whenever the Warehouse Officer dispatches an order, the system automatically suggests the best batches using First-In, First-Out (FIFO) or First-Expired, First-Out (FEFO) rules to prevent spoilage, though the officer can also choose to select a batch manually if needed. On the other hand the Farm Manager takes care of system setup and oversight by managing items, warehouse and suppliers. Also both the Farm Manager and the Warehouse Officer can check current stock levels, view batch details, and monitor low-stock and expiry alerts. Finally, the Distributor uses the customer-facing side of the system to browse available products, place new orders, track order progress and cancel orders before they are dispatched.

### Use Case Narratives

#### UC-01 Receive Stock

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-03

**Precondition**

The user is logged in as a Warehouse Officer. An active item and warehouse exist. Supplier Purchase requires an active supplier.

**Trigger**

Goods arrive and the officer opens Receive Stock.

**Main success scenario**

1. Choose Supplier Purchase or Farm Production as the source.
2. Then select an active supplier, or enter the farm source description and harvest or production date.
3. Then select the item and also warehouse; enter a positive quantity and receiving date.
4. Then enter an expiry date where its required by the item category or FEFO rule.
5. Finally submit the receipt. The system validates the details and checks the batch ID and any supplied transaction token.
6. The system saves the batch and receipt together, increases stock, and confirms the saved receipt.

**Alternative flows**

- A1. At steps 2-4, missing details, an inactive selection or an invalid quantity cause an error. No stock is added.
- A2. At step 4, a required expiry date that is missing or earlier than the receiving date is rejected.
- A3. At step 5, an existing batch ID or a previously used transaction token is rejected without a second stock increase.

**Postcondition**

A new batch and receipt exist; the warehouse balance increases by the accepted quantity.

**Business rules**

Each delivery creates a separate batch. Expiry classification depends on the Bangladesh local date; receipt does not guarantee every batch starts as Available.

**Non-functional requirements**

NFR-02, NFR-04, NFR-05, NFR-08, NFR-10, NFR-12. Receipt token checks require a supplied token; duplicate batch IDs are also checked.

---

#### UC-02 Record Input Usage

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-05A

**Precondition**

The user is logged in as a Warehouse Officer. A non-expired farming-input batch has a positive remaining quantity.

**Trigger**

The officer opens Record Usage.

**Main success scenario**

1. Select the input batch; its warehouse is identified from the batch.
2. Enter the quantity, usage date and purpose.
3. The system checks the item type, expiry and remaining balance.
4. The system saves the usage record and deduction together and shows confirmation.

**Alternative flows**

- A1. At steps 1-3, a finished product or expired batch cannot be issued for normal usage.
- A2. At steps 2-3, a missing purpose, invalid quantity or quantity above the balance is rejected.
- A3. A repeated request with the same supplied transaction token is rejected without a second deduction.

**Postcondition**

The balance is reduced and a usage record is saved. A zero balance means the batch is empty.

**Business rules**

Usage is for farming inputs only. Invalid requests leave the balance unchanged.

**Non-functional requirements**

NFR-02, NFR-03, NFR-04, NFR-05, NFR-08, NFR-10, NFR-12. Duplicate-token protection depends on the token being supplied.

---

#### UC-03 Record Wastage

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-05B

**Precondition**

The user is logged in as a Warehouse Officer. A batch of an input or finished product has stock remaining.

**Trigger**

The officer opens Record Wastage.

**Main success scenario**

1. Select the batch and review its warehouse and balance.
2. Enter the date, a positive quantity, and a reason: spoilage, expiry, damage or other.
3. The system validates the reason and checks the quantity against the balance.
4. The system saves the wastage record and deduction together and shows confirmation.

**Alternative flows**

- A1. Expired stock remains eligible for wastage; this does not create a sale.
- A2. At steps 2-3, a missing or invalid reason or invalid quantity is rejected.
- A3. A quantity above the balance is rejected. A repeated supplied transaction token cannot repeat the deduction.

**Postcondition**

The balance is reduced and a wastage record is saved with officer, batch, warehouse, date, quantity and reason.

**Business rules**

No separate approval step is required for large write-offs. A full write-off leaves the batch empty.

**Non-functional requirements**

NFR-02, NFR-03, NFR-04, NFR-05, NFR-08, NFR-10, NFR-12.

---

#### UC-04 Review Order

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-7C

**Precondition**

The user is logged in as a Warehouse Officer. An order exists with status Placed.

**Trigger**

The officer opens a placed order for review.

**Main success scenario**

1. Open the orders list and select a Placed order.
2. Review the order details and relevant stock information.
3. Choose Approve and submit the decision.
4. The system saves Approved status and makes it visible through order tracking.

**Alternative flows**

- A1. At step 3, choose Reject and provide a reason; the system saves Rejected status and the reason.
- A2. A rejection without a reason is rejected and the order remains Placed.
- A3. If the order is no longer Placed, including cancellation before review, the system blocks the review action.

**Postcondition**

The order becomes Approved or Rejected after a valid decision.

**Business rules**

Review does not reserve or deduct stock. Approval does not guarantee that stock will still be sufficient at dispatch.

**Non-functional requirements**

NFR-08, NFR-10, NFR-12.

---

#### UC-05 Dispatch Order

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-7D; US-06

**Precondition**

The user is logged in as a Warehouse Officer. The order exists and is Approved.

**Trigger**

The officer selects an Approved order for dispatch.

**Main success scenario**

1. Open the Approved order and review all product lines.
2. Prepare allocations using automatic FIFO/FEFO selection (UC-06) or manual batch selection (UC-07).
3. Confirm the batch allocations for the entire order.
4. The system rechecks order status, batch expiry, remaining stock and allocated quantities.
5. The system saves all deductions, dispatch records and Dispatched status together then shows confirmation.

**Alternative flows**

- A1. At step 4, an order that is not Approved cannot be dispatched.
- A2. If a line cannot be fully allocated or any allocation is invalid, dispatch is blocked; no stock is deducted and an otherwise Approved order remains Approved.
- A3. A repeated confirmation for an already Dispatched order is rejected without additional deductions.

**Postcondition**

All order lines are dispatched and stock is reduced once, or the dispatch has no stock effect.

**Business rules**

Partial dispatch is not allowed. Order prices are those saved when the order was placed. Automatic and manual selection are alternatives; validation is required for both.

**Non-functional requirements**

NFR-02, NFR-03, NFR-04, NFR-05, NFR-08, NFR-10, NFR-12.

---

#### UC-06 Suggest Batches using FIFO or FEFO

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-06

**Precondition**

The user is logged in as a Warehouse Officer. The officer is preparing quantities for an Approved order.

**Trigger**

Automatic batch allocation is requested during dispatch preparation.

**Main success scenario**

1. Find batches for each ordered item.
2. Exclude expired batches and batches with zero remaining quantity.
3. Sort eligible batches using the item rotation rule.
4. Allocate the requested quantity across one or more batches.
5. Show batch IDs, warehouses, allocated quantities and any shortfall.

**Alternative flows**

- A1. If eligible stock is insufficient, report the shortfall. No stock is deducted by this use case.
- A2. The officer may use UC-07 to prepare a different eligible allocation before dispatch.

**Postcondition**

A suggested allocation and its fulfilment result are available,stock and order status remain unchanged.

**Business rules**

FIFO: receiving date, then batch ID. FEFO: expiry date, then receiving date, then batch ID. The code places a missing expiry date after dated batches for FEFO.

**Non-functional requirements**

NFR-03, NFR-12. Suggestions are revalidated at dispatch; they do not reserve stock.

---

#### UC-07 Select Batches Manually

**Actors**

Primary: Warehouse Officer. Secondary: None.

**SRS reference**

US-06; US-7D

**Precondition**

The user is logged in as a Warehouse Officer. An Approved order is being prepared for dispatch.

**Trigger**

The officer chooses manual allocation instead of the automatic allocation.

**Main success scenario**

1. Review the item and quantity required for each order line.
2. Choose batches and quantities for the item.
3. Submit the manual allocations with dispatch confirmation.
4. The system checks the allocations before allowing dispatch to continue through UC-05.

**Alternative flows**

- A1. An expired or empty batch, an invalid quantity, insufficient balance or a total that differs from the order-line quantity blocks dispatch.
- A2. The officer corrects the allocation and submits again; invalid allocation does not change stock.

**Postcondition**

A valid manual allocation can be used for dispatch. Selection by itself does not deduct stock.

**Business rules**

A manual choice must remain eligible for the requested item and quantity. It is an alternative to automatic allocation, not a mandatory extension of automatic suggestions.

**Non-functional requirements**

NFR-02, NFR-03, NFR-04, NFR-12. This states the required allocation behaviour; it is not evidence that every manual-allocation edge case has been tested.

---

#### UC-08 View Alerts

**Actors**

Primary: Farm Manager or Warehouse Officer. Secondary: None.

**SRS reference**

US-8A; US-8B

**Precondition**

The user is logged in as Farm Manager or Warehouse Officer. The user has the appropriate role; item thresholds and relevant expiry dates are available.

**Trigger**

The user opens or refreshes Alerts.

**Main success scenario**

1. The system totals usable stock for active items across warehouses.
2. Show Low Stock when usable stock is below the item minimum.
3. For batches with stock remaining, show Expiring Soon when expiry is today through three calendar days ahead.
4. Show Expired when today is later than expiry, with relevant batch details.

**Alternative flows**

- A1. If there are no matching alerts, show an empty-state message.
- A2. A refreshed low-stock alert disappears when usable stock reaches or exceeds the minimum.
- A3. Zero-balance batches do not produce active expiry alerts. A Distributor cannot access internal alerts.

**Postcondition**

The user sees the current stock and expiry alerts; viewing does not alter stock.

**Business rules**

Use the Bangladesh local date. A batch expiring today is Expiring Soon rather than Expired. Alerts appear in the application only, without SMS or email.

**Non-functional requirements**

NFR-03, NFR-12.

---

#### UC-09 View Stock

**Actors**

Primary: Farm Manager or Warehouse Officer. Secondary: None.

**SRS reference**

US-04

**Precondition**

The user is logged in as Farm Manager or Warehouse Officer. The user is allowed to view internal stock. Records may be empty.

**Trigger**

The user opens Stock.

**Main success scenario**

1. Request the stock overview.
2. Optionally filter by warehouse or other supported selections.
3. Show item, batch and warehouse balances and relevant totals; distinguish usable and expired stock.

**Alternative flows**

- A1. If the empty-batch option is enabled, include zero-balance historical batches.
- A2. If no stock matches, show an empty-state message.

**Postcondition**

The stock information is displayed without changing records.

**Business rules**

Empty batches are hidden by default. Expired balances remain visible but are excluded from usable and dispatchable quantities.

**Non-functional requirements**

NFR-01, NFR-03, NFR-11, NFR-12. The response-time target requires measurement.

---

#### UC-10 Manage Items

**Actors**

Primary: Farm Manager. Secondary: None.

**SRS reference**

US-01A; US-01B; US-01C

**Precondition**

The user is logged in as Farm Manager. The Manager is logged in; an existing item is required for edit or status changes.

**Trigger**

The Manager opens the item catalogue.

**Main success scenario**

1. Choose Add and enter name, category, type, unit, storage requirements, packaging details, minimum stock level and FIFO/FEFO rule.
2. For a finished product, enter a non-negative selling price.
3. The system validates the details, including duplicate name and category.
4. Save the new active item and show confirmation.

**Alternative flows**

- A1. Edit: select an item, change permitted details, validate and save. A unit change is blocked after transactions exist.
- A2. Deactivate: allow only when total remaining stock is zero and no Placed or Approved order contains the item.
- A3. Reactivate: change an existing inactive item to Active.
- A4. Missing required details, duplicate name/category or invalid price block saving.

**Postcondition**

The item is created, updated, deactivated or reactivated after a valid action.

**Business rules**

Historical records remain. Price changes affect new orders only. Expiry-tracked items require expiry information for their batches. Item reactivation is supported by the supplied code.

**Non-functional requirements**

NFR-08, NFR-10, NFR-12.

---

#### UC-11 Manage Warehouses

**Actors**

Primary: Farm Manager. Secondary: None.

**SRS reference**

US-02A

**Precondition**

The user is logged in as Farm Manager. The Manager is logged in; an existing warehouse is required for edit or status changes.

**Trigger**

The Manager opens Warehouses.

**Main success scenario**

1. Choose Add and enter the warehouse name, location and storage type.
2. The system checks the required fields.
3. Save the active warehouse and show confirmation.

**Alternative flows**

- A1. Edit: select an existing warehouse and save permitted detail changes.
- A2. Deactivate: block the action while any stock remains, including expired stock; otherwise mark Inactive.
- A3. Reactivate: the supplied implementation can make an inactive warehouse Active again.
- A4. Missing required creation fields block saving.

**Postcondition**

The warehouse record is created or its details or active status change.

**Business rules**

Inactive warehouses cannot be selected for new receipts. History remains. Inter-warehouse transfers and automatic capacity checking are outside scope. Reactivation is an implementation-supported action.

**Non-functional requirements**

NFR-08, NFR-10, NFR-12.

---

#### UC-12 Manage Suppliers

**Actors**

Primary: Farm Manager. Secondary: None.

**SRS reference**

US-02B; US-02C

**Precondition**

The user is logged in as Farm Manager. The Manager is logged in; an existing supplier is required for edit or status changes.

**Trigger**

The Manager opens Suppliers.

**Main success scenario**

1. Choose Add and enter the supplier name, phone, address and supplied-item information.
2. The system validates required contact details.
3. Save the active supplier and show confirmation.

**Alternative flows**

- A1. Search by name: show matching supplier records.
- A2. Edit: save permitted changes to an existing supplier.
- A3. Deactivate: make the supplier unavailable for new purchase receipts.
- A4. Reactivate: make an inactive supplier available for new purchase receipts again.
- A5. Missing required name, phone or address blocks creation.

**Postcondition**

The supplier is created, updated, deactivated or reactivated, or search results are shown.

**Business rules**

A supplier may supply several items. Deactivation preserves earlier receipts and history.

**Non-functional requirements**

NFR-08, NFR-10, NFR-12.

---

#### UC-13 View Products

**Actors**

Primary: Distributor. Secondary: None.

**SRS reference**

US-7A

**Precondition**

The user is logged in as a Distributor. The Distributor is logged in. The product list may be empty.

**Trigger**

The Distributor opens available products.

**Main success scenario**

1. Request the available product list.
2. The system selects active finished products with usable stock.
3. Show product details, unit, selling price and available quantity.

**Alternative flows**

- A1. If no products are available, show an empty-state message.

**Postcondition**

The Distributor sees the products available for ordering.

**Business rules**

Farming inputs are not offered. Expired and zero-balance batches do not contribute to the available quantity.

**Non-functional requirements**

NFR-03, NFR-11, NFR-12.

---

#### UC-14 Place Order

**Actors**

Primary: Distributor. Secondary: None.

**SRS reference**

US-7B

**Precondition**

The user is logged in as a Distributor. The Distributor is logged in and selects an available finished product.

**Trigger**

The Distributor chooses Place Order.

**Main success scenario**

1. Select one or more products and enter quantities.
2. Enter the customer name and phone number.
3. Submit the order.
4. The system validates positive quantities and checks usable stock.
5. Save current selling prices with the order lines, create Placed status and return the order number.

**Alternative flows**

- A1. Missing name or phone, an invalid or non-positive quantity, or quantity above usable stock causes an error without creating the order.
- A2. An inactive item or farming input cannot be ordered.

**Postcondition**

A Placed order is saved and available for Warehouse Officer review.

**Business rules**

Placing an order does not reserve or deduct stock. Saved line prices are not changed by later catalogue price changes.

**Non-functional requirements**

NFR-02, NFR-08, NFR-10, NFR-12.

---

#### UC-15 Track Order

**Actors**

Primary: Distributor. Secondary: None.

**SRS reference**

US-7E

**Precondition**

The user is logged in as a Distributor. The Distributor is logged in and knows the order number and the phone number used for that order.

**Trigger**

The Distributor opens order tracking.

**Main success scenario**

1. Enter the order number and phone number.
2. The system checks that both values match a saved order.
3. Show that order and its current status; show the rejection reason where applicable.

**Alternative flows**

- A1. If a field is missing or the values do not match, show an error without revealing order details.

**Postcondition**

The matching order is displayed; stock and order status do not change.

**Business rules**

Order number and matching phone are required. Do not assume an account-owned order list: the supplied tracking service uses these two values.

**Non-functional requirements**

NFR-12.

---

#### UC-16 Cancel Order

**Actors**

Primary: Distributor. Secondary: None.

**SRS reference**

US-7F

**Precondition**

The user is logged in as a Distributor. The Distributor is logged in and has retrieved the order using its order number and matching phone.

**Trigger**

The Distributor chooses Cancel for a Placed or Approved order.

**Main success scenario**

1. Select Cancel and confirm the action.
2. The system checks the order and submitted cancellation details.
3. Verify that the order is Placed or Approved.
4. Save Cancelled status and show the result.

**Alternative flows**

- A1. An order that is Dispatched, Rejected or already Cancelled cannot be cancelled.
- A2. If the order cannot be found or supplied matching details fail validation, show an error and keep the record unchanged.

**Postcondition**

The order becomes Cancelled after a valid request; stock remains unchanged.

**Business rules**

Returns are outside scope. Cancellation does not release reserved stock because placing and approving orders do not reserve it.

**Non-functional requirements**

NFR-08, NFR-12.

---

#### UC-17 Log In

**Actors**

Primary: Farm Manager, Warehouse Officer or Distributor. Secondary: None.

**SRS reference**

US-09A

**Precondition**

An assigned account exists; the user can reach the login page. An existing session is not required.

**Trigger**

The user opens the application or is asked to sign in.

**Main success scenario**

1. Enter the assigned username and password.
2. Submit the login form.
3. The system verifies the credentials against the saved password hash.
4. Create a session and open the role-based home page with permitted menus and shortcuts.

**Alternative flows**

- A1. Missing credentials cause a validation message.
- A2. An unknown username or wrong password produces the same invalid-credentials message; no session is created.
- A3. Without a valid session, protected actions are denied. A role cannot use another role's protected functions.

**Postcondition**

A valid session exists and the user can access permitted functions.

**Business rules**

Account creation and management are outside scope. The supplied code uses bearer sessions stored in server memory and an eight-hour session lifetime.

**Non-functional requirements**

NFR-12. Password hashes are stored instead of plain-text passwords.

---

#### UC-18 Log Out

**Actors**

Primary: Farm Manager, Warehouse Officer or Distributor. Secondary: None.

**SRS reference**

US-09B

**Precondition**

The user has a logged-in session.

**Trigger**

The user chooses Log Out.

**Main success scenario**

1. Submit the logout request.
2. The system invalidates the session token.
3. The application clears local session details and returns to login.

**Alternative flows**

- A1. If the session has expired, the next protected request requires login again.
- A2. After logout, a request using the old token cannot access protected functions.

**Postcondition**

The user must log in again before using protected functions; inventory records remain unchanged.

**Business rules**

Logging out ends access for the current session, without deleting the account or stock records.

**Non-functional requirements**

NFR-12.

---

## 2.2 State Diagrams

**State Diagram**

**https://drive.google.com/file/d/1ZAlyOo-VSeYYex3P5eV2uSl-nRMZTJBU/view?usp=drive_link**

In the State Machine Diagrams it shows how four key records in the system Order, Batch, Supplier, and Item change from one status to another over time. First, the Order State Diagram tracks a distributor's order from start to finish. When a distributor submits an order, it will begin in the Placed state while waiting for a Warehouse Officer to review it. If accepted, it moves to the Approved state, where minor pre-dispatch updates can still happen, and once the items are shipped, it moves to Dispatched and ends. On the other hand if the order fails review, it moves straight from Placed to Rejected, or if the distributor cancels it before shipping, it moves from Placed or Approved to Canceled, both of which also end the order's lifecycle.

Again next, the Batch State Diagram tracks all the shelf life and stock quantity of product batches from intake until they run out. So when a new batch is registered, the system will immediately check its expiry date and place it into Available, Expiring Soon, or Expired. Fresh batches start as Available and can move to Expiring Soon as their expiry date nears, directly to Expired if time runs out, or to Empty if all stock is used or dispatched. Batches marked Expiring Soon are prioritized for dispatch so that they get used in time to reach Empty, though they still become Expired if their expiration date passes first. So Once a batch is Expired, it cannot be shipped, and after it is cleared out as wastage, it will move to Empty and conclude its lifecycle.

So finally, the Supplier and Item State Diagrams manage ongoing availability in the system. Again newly added suppliers start in the Active state so they can supply incoming stock, and if a partnership is paused, they move to Inactive until reinstated back to Active. Similarly, newly created agricultural items will start in the Active state so they can be received into inventory and ordered by distributors. When items go out of season or are temporarily discontinued, they switch to Inactive, and they can be switched back to Active whenever they return to regular farm operations.

---

## 2.3 Context-Level Data Flow Diagram (DFD Level 0)

**DFD(Context Level) Diagram**

**https://drive.google.com/file/d/1GyA2sYODXYIutfC559ZhgSiict5PN6t4/view?usp=drive_link**

In the Context-Level Data Flow Diagram (DFD Level 0) shows the entire Smart Agricultural Product Inventory Management System as a single central process (Process 0) and maps how information moves between the system and also shows the projects three main users: the Farm Manager, the Distributor, and the Warehouse Officer.

First of all, the Farm Manager provides the system with core setup information by entering supplier details, warehouse details, and also item details. In feedback , the system will send back live stock levels and automated alerts so the manager can plan ahead accordingly and prevent shortages or spoilage. Next, the Distributor interacts with the system by sending in new order requests and cancellation requests, while the system responds with an up-to-date product list for browsing and real-time order status updates as orders are reviewed, approved, dispatched or canceled accordingly.

Finally, the Warehouse Officer exchanges the most daily operational data with the system. The system provides the officer with incoming order details, automated FIFO/FEFO batch suggestions, current stock levels and operational alerts. So by using this information, the Warehouse Officer sends back stock and wastage records, order approval or rejection decisions, chosen batches for fulfillment, and final dispatch confirmations once orders leave the warehouse.