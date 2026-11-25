# Software Design Specification (SDS)
## Smart Agricultural Product Inventory Management System

This document describes the design of the system. It contains the UML Use Case Diagram, the narratives of all use cases, the UML State Diagram and the Data Flow Diagram (DFD) Level 0. All parts follow the requirements in the [[Software Requirements Specification (SRS)]].

---

# 1. UML Use Case Diagram

![Use Case Diagram](
<img width="1362" height="972" alt="Usecase Diagram" src="https://github.com/user-attachments/assets/38fe7d73-773e-4346-a553-0df308a4ccfe" />
)

The system has three actors: **Farm Manager**, **Warehouse Officer** and **Distributor**. Every user logs in before using the system (default function), so login and logout is not drawn as a separate use case.

| Actor | Use cases |
|---|---|
| **Warehouse Officer** | Receive Stock, Record Usage, Record Wastage, Review Order, Dispatch Order, View Alerts, View Stock |
| **Farm Manager** | Manage Items, Manage Warehouses, Manage Suppliers, View Alerts, View Stock |
| **Distributor** | View Products, Place Order, Track and Cancel Orders |

**Relationships between use cases**
- **Dispatch Order «include» Suggest Batches (FIFO/FEFO):** every dispatch must first get a batch suggestion.
- **Select Batch Manually «extend» Suggest Batches (FIFO/FEFO):** the officer can choose other batches only if they do not agree with the suggestion.

| ID | Use case |
|---|---|
| UC-01 | Receive Stock |
| UC-02 | Record Usage |
| UC-03 | Record Wastage |
| UC-04 | Review Order |
| UC-05 | Dispatch Order |
| UC-06 | Suggest Batches (FIFO/FEFO) |
| UC-07 | Select Batch Manually |
| UC-08 | View Alerts |
| UC-09 | View Stock |
| UC-10 | Manage Items |
| UC-11 | Manage Warehouses |
| UC-12 | Manage Suppliers |
| UC-13 | View Products |
| UC-14 | Place Order |
| UC-15 | Track and Cancel Orders |

---

# 2. Use Case Narratives

## Use Case 01

| Field | Description |
|---|---|
| **Use case name** | Receive Stock |
| **Actors** | Primary: Warehouse Officer; Secondary: None |
| **Precondition** | The item and warehouse are Active. For a supplier purchase, the supplier is Active. |
| **Trigger** | Goods arrive and the officer chooses Receive Stock. |
| **Main success scenario** | 1. Officer chooses the source: Supplier Purchase or Farm Production/Harvest.<br>2. Officer selects an active supplier, or enters the source description and production/harvest date.<br>3. Officer selects the item and warehouse, and enters the quantity and receiving date.<br>4. For an expiry-tracked item, the officer enters the expiry date.<br>5. System validates and creates a new batch (Available, or Expiring Soon if 3 days or less are left).<br>6. System increases the warehouse stock and shows a confirmation. |
| **Alternative flows** | - At step 2, if the supplier is inactive, the system does not allow it and the officer selects another supplier.<br>- At step 3, if the quantity is zero or negative, the system shows an error and the officer enters the quantity again.<br>- At step 4, if the expiry date is earlier than the receiving date, the system rejects it and the officer enters the date again.<br>- At step 5, if the same confirmation is sent again, the system does not create a second batch. |
| **Postcondition** | A new batch is created and the warehouse stock is increased. |
| **Non-functional** | Repeating the same confirmation never creates a second batch (NFR-05), and dates use Bangladesh local time. |

## Use Case 02

| Field | Description |
|---|---|
| **Use case name** | Record Usage |
| **Actors** | Primary: Warehouse Officer; Secondary: None |
| **Precondition** | An input item batch with a balance exists and is not expired. |
| **Trigger** | An input is used on the farm and the officer chooses Record Usage. |
| **Main success scenario** | 1. Officer selects the batch and warehouse.<br>2. Officer enters the quantity, date and purpose.<br>3. System checks the quantity against the batch balance.<br>4. System reduces the balance (for example 100 kg − 20 kg = 80 kg).<br>5. If the balance reaches zero, the batch becomes Empty. System confirms. |
| **Alternative flows** | - At step 1, if the batch is expired, the system does not allow it for normal use.<br>- At step 1, if the item is a finished product, the system does not allow it because usage is for inputs only.<br>- At step 3, if the quantity is more than the balance, the system shows an error and the officer enters the quantity again. |
| **Postcondition** | The balance is reduced and a usage record is saved. |
| **Non-functional** | The recorded balance always equals what is really left. |

## Use Case 03

| Field | Description |
|---|---|
| **Use case name** | Record Wastage |
| **Actors** | Primary: Warehouse Officer; Secondary: None |
| **Precondition** | A batch (input or finished product) with a balance exists. |
| **Trigger** | Stock is spoiled, expired or damaged and the officer chooses Record Wastage. |
| **Main success scenario** | 1. Officer selects the batch and warehouse.<br>2. Officer enters the date, quantity and reason (spoilage, expiry, damage or other).<br>3. System checks the quantity against the balance.<br>4. System reduces the balance and saves the record (officer, batch, warehouse, date, quantity, reason).<br>5. If the balance reaches zero, the batch becomes Empty. System confirms. |
| **Alternative flows** | - At step 1, if the batch is expired, the system still allows wastage and the balance falls without creating a sale.<br>- At step 2, if the reason is missing, the system asks the officer to enter a reason.<br>- At step 3, if the quantity is more than the balance, the system shows an error and the officer enters the quantity again. |
| **Postcondition** | The balance is reduced and a wastage record is saved. |
| **Non-functional** | There is no approval step in this version. Every record keeps the officer, date and reason for traceability. |

## Use Case 04

| Field | Description |
|---|---|
| **Use case name** | Review Order |
| **Actors** | Primary: Warehouse Officer; Secondary: None |
| **Precondition** | An order is in the Placed state. |
| **Trigger** | Officer opens the list of Placed orders. |
| **Main success scenario** | 1. Officer opens the list of Placed orders.<br>2. Officer selects an order.<br>3. Officer checks the order details and the available stock.<br>4. Officer approves the order.<br>5. System sets the order to Approved and the Distributor can see the new status. |
| **Alternative flows** | - At step 2, if the Distributor cancelled the order before review, the order is Cancelled and the officer cannot review it.<br>- At step 4, if the officer rejects the order, the officer enters a reason and the system sets the order to Rejected. |
| **Postcondition** | The order is either Approved or Rejected. |
| **Non-functional** | Stock is not reserved when an order is approved. |

## Use Case 05

| Field | Description |
|---|---|
| **Use case name** | Dispatch Order |
| **Actors** | Primary: Warehouse Officer; Secondary: None |
| **Precondition** | The order is in the Approved state. |
| **Trigger** | Officer selects an Approved order to dispatch. |
| **Main success scenario** | 1. Officer selects the Approved order.<br>2. System suggests batches (UC-06).<br>3. Officer confirms the suggested batches.<br>4. System checks stock, expiry and allocations again.<br>5. System deducts the stock once and sets the order to Dispatched. |
| **Alternative flows** | - At step 3, if the officer does not agree with the suggestion, the officer uses Select Batch Manually (UC-07), and the flow continues at step 4.<br>- At step 4, if any order line cannot be filled, the system deducts nothing, keeps the order Approved and shows a shortage message. Partial dispatch is not allowed. |
| **Postcondition** | The order is Dispatched and the stock is reduced. |
| **Non-functional** | Stock is deducted only once and dispatch is all or nothing. |

## Use Case 06

| Field | Description |
|---|---|
| **Use case name** | Suggest Batches (FIFO/FEFO) |
| **Actors** | Primary: Warehouse Officer (through Dispatch Order); Secondary: None |
| **Precondition** | An Approved order is being dispatched. |
| **Trigger** | Dispatch Order runs this use case («include»). |
| **Main success scenario** | 1. System finds the batches of each ordered item.<br>2. System leaves out Expired and Empty batches.<br>3. System sorts the batches by the item's rotation rule (FIFO or FEFO).<br>4. System picks batches until the ordered quantity is covered, using several batches if needed (for example 20 litres from one batch and 10 from the next).<br>5. System shows each suggestion with batch, warehouse and quantity. |
| **Alternative flows** | - At step 4, if the total usable stock is not enough, the system shows a shortage message and the order stays Approved.<br>- At step 5, if the officer wants other batches, they use Select Batch Manually (UC-07) («extend»). |
| **Postcondition** | A list of suggested batches is shown. |
| **Non-functional** | FIFO: earliest receiving date first, ties by batch ID. FEFO: earliest expiry date first, then earliest receipt, then batch ID. |

## Use Case 07

| Field | Description |
|---|---|
| **Use case name** | Select Batch Manually |
| **Actors** | Primary: Warehouse Officer; Secondary: None |
| **Precondition** | An Approved order is being dispatched. |
| **Trigger** | Officer chooses to change the suggestion («extend»). |
| **Main success scenario** | 1. Officer chooses to change the suggestion.<br>2. Officer selects other batches and quantities.<br>3. System checks each selected batch.<br>4. System accepts the selection and shows it as the new allocation. |
| **Alternative flows** | - At step 3, if a selected batch is Expired, Empty or has insufficient quantity, the system rejects it, shows an error and returns to step 2. |
| **Postcondition** | The selected batches replace the suggestion. |
| **Non-functional** | The system never allows Expired, Empty or insufficient batches, even when picked by hand. |

## Use Case 08

| Field | Description |
|---|---|
| **Use case name** | View Alerts |
| **Actors** | Primary: Warehouse Officer, Farm Manager; Secondary: None |
| **Precondition** | Items have a minimum stock level and expiry-tracked batches have expiry dates. |
| **Trigger** | User opens the alerts page. |
| **Main success scenario** | 1. User opens the alerts page.<br>2. System adds up each item's usable stock across all warehouses.<br>3. System shows a Low Stock alert if the total is below the minimum (for example 15 kg against 20 kg).<br>4. System shows Expiring Soon for batches with remaining stock that expire within 3 calendar days (item, batch, warehouse, quantity, expiry date).<br>5. System shows Expired batches, which are blocked from usage and dispatch. |
| **Alternative flows** | - At step 2, if there are no alerts, the system shows "No alerts".<br>- At step 3, if the stock reaches the minimum level, the Low Stock alert disappears.<br>- At step 4, if the batch is Empty, there is no alert. |
| **Postcondition** | The user sees the current alerts. |
| **Non-functional** | Dates use Bangladesh local time and a batch is valid through the end of its expiry day. Alerts appear inside the application only (no SMS or email). |

## Use Case 09

| Field | Description |
|---|---|
| **Use case name** | View Stock |
| **Actors** | Primary: Warehouse Officer, Farm Manager; Secondary: None |
| **Precondition** | At least one item and one warehouse exist. |
| **Trigger** | User opens the stock page. |
| **Main success scenario** | 1. User opens the stock page.<br>2. User filters by warehouse (optional).<br>3. System shows stock by item, batch and warehouse, with totals (for example T01 200 kg + T02 150 kg = 350 kg). |
| **Alternative flows** | - At step 2, if the user chooses to show Empty batches, the system includes them.<br>- At step 3, if nothing matches the filter, the system shows "No stock found". |
| **Postcondition** | The user sees the current stock. |
| **Non-functional** | Empty batches are hidden by default. Expired stock is shown with an Expired label and excluded from usable and dispatchable quantities. |

## Use Case 10

| Field | Description |
|---|---|
| **Use case name** | Manage Items |
| **Actors** | Primary: Farm Manager; Secondary: None |
| **Precondition** | None |
| **Trigger** | Manager chooses to add, edit, deactivate or reactivate an item. |
| **Main success scenario** | 1. Manager chooses the action.<br>2. Manager enters the name, category, type (Input or Finished Product), unit, storage requirements, packaging details, minimum stock level and rotation rule (FIFO or FEFO). For a finished product, the manager also enters the selling price.<br>3. System validates the details.<br>4. System saves the item. |
| **Alternative flows** | - At step 1, if the manager deactivates an item while stock is not zero or the item has Placed or Approved orders, the system blocks it.<br>- At step 1, if the manager reactivates an Inactive item, the item becomes Active.<br>- At step 3, if the item is a duplicate (same name and category), the system blocks it.<br>- At step 3, if the selling price is negative, the system rejects it.<br>- At step 3, if the unit is changed after transactions exist, the system does not allow it. |
| **Postcondition** | The item is saved as Active or Inactive. |
| **Non-functional** | Inputs and finished products share one catalog. A price change affects only new orders. History stays after deactivation. |

## Use Case 11

| Field | Description |
|---|---|
| **Use case name** | Manage Warehouses |
| **Actors** | Primary: Farm Manager; Secondary: None |
| **Precondition** | None |
| **Trigger** | Manager chooses to add, edit or deactivate a warehouse. |
| **Main success scenario** | 1. Manager chooses the action.<br>2. Manager enters the name, location and storage type (for example cold storage or dry store).<br>3. System saves the warehouse. |
| **Alternative flows** | - At step 1, if the manager deactivates a warehouse while its stock is not zero, the system blocks it. |
| **Postcondition** | The warehouse record is saved. |
| **Non-functional** | There is no automatic capacity checking. |

## Use Case 12

| Field | Description |
|---|---|
| **Use case name** | Manage Suppliers |
| **Actors** | Primary: Farm Manager; Secondary: None |
| **Precondition** | None |
| **Trigger** | Manager chooses to add, edit, search, deactivate or reactivate a supplier. |
| **Main success scenario** | 1. Manager chooses the action.<br>2. Manager enters the name, phone number, address and the items supplied (one supplier can supply several items).<br>3. System saves the supplier. |
| **Alternative flows** | - At step 1, if the manager searches by name, the system shows the matching suppliers.<br>- At step 1, if the manager reactivates an Inactive supplier, the supplier becomes Active.<br>- At step 2, if required details are missing, the system shows an error. |
| **Postcondition** | The supplier is saved as Active or Inactive. |
| **Non-functional** | An inactive supplier cannot be chosen for new receipts, but earlier receipts stay unchanged. |

## Use Case 13

| Field | Description |
|---|---|
| **Use case name** | View Products |
| **Actors** | Primary: Distributor; Secondary: None |
| **Precondition** | At least one finished product is Active. |
| **Trigger** | Distributor opens the product list. |
| **Main success scenario** | 1. Distributor opens the product list.<br>2. System shows Active finished products with unit, price and dispatchable quantity. |
| **Alternative flows** | - At step 2, if no products are available, the system shows "No products available". |
| **Postcondition** | The Distributor sees the product list. |
| **Non-functional** | Inputs and purchase costs are hidden from the Distributor. Expired stock is not counted in the dispatchable quantity. |

## Use Case 14

| Field | Description |
|---|---|
| **Use case name** | Place Order |
| **Actors** | Primary: Distributor; Secondary: None |
| **Precondition** | At least one product is available. |
| **Trigger** | Distributor chooses products and selects Place Order. |
| **Main success scenario** | 1. Distributor selects products and quantities.<br>2. Distributor enters name and phone number.<br>3. Distributor submits the order.<br>4. System checks the quantities against the dispatchable stock.<br>5. System saves the selling price with each line, creates the order as Placed and gives an order number. |
| **Alternative flows** | - At step 2, if the name or phone number is missing, the system asks for it.<br>- At step 4, if the quantity is zero or more than the dispatchable stock, the system shows an error and returns to step 1. |
| **Postcondition** | A Placed order exists and the Warehouse Officer can review it. |
| **Non-functional** | Stock is not reserved when the order is placed. The saved price is not changed by later price changes. |

## Use Case 15

| Field | Description |
|---|---|
| **Use case name** | Track and Cancel Orders |
| **Actors** | Primary: Distributor; Secondary: None |
| **Precondition** | The Distributor has the order number and the phone number used for the order. |
| **Trigger** | Distributor opens order tracking. |
| **Main success scenario** | 1. Distributor enters the order number and phone number.<br>2. System shows only that order and its status.<br>3. Distributor chooses cancel.<br>4. System sets the order to Cancelled. |
| **Alternative flows** | - At step 2, if the order number and phone number do not match, the system shows an error.<br>- At step 3, if the distributor only wants to track the order, the flow ends at step 2.<br>- At step 3, if the order is Dispatched, Rejected or Cancelled, the system does not allow cancellation. |
| **Postcondition** | The Distributor sees the latest status. A cancelled order is Cancelled. |
| **Non-functional** | Only the order matching the entered order number and phone number is shown. Cancel is allowed only while the order is Placed or Approved. Returns are not included. |

---

# 3. UML State Diagram

![State Diagram](
<img width="802" height="1221" alt="State Diagram" src="https://github.com/user-attachments/assets/b8d2ca75-b566-4044-afa1-4911888d181a" />
)

The state diagram shows the life cycle of four objects: Order, Batch, Supplier and Item.

## 3.1 Order

| From | Event | To |
|---|---|---|
| (Start) | Place order | Order Placed |
| Order Placed | Approve | Order Approved |
| Order Placed | Reject | Order Rejected (end) |
| Order Placed | Cancel | Order Cancelled (end) |
| Order Approved | Dispatch | Dispatched (end) |
| Order Approved | Cancel | Order Cancelled (end) |

An order starts as Placed. The Warehouse Officer approves or rejects it. An Approved order can be dispatched. The Distributor can cancel an order only while it is Placed or Approved. Rejected, Cancelled and Dispatched are final states.

## 3.2 Batch

| From | Event | To |
|---|---|---|
| (Start) | Product received | Available |
| Available | 3 days left | Expiring Soon |
| Available | Used up | Empty |
| Available | Wastage | Empty |
| Expiring Soon | Expiry passed | Expired |
| Expiring Soon | Used up | Empty |
| Expiring Soon | Wastage | Empty |
| Expired | Wastage | Empty |
| Empty | (end) | End |

A new batch is Available. When 3 days are left, it becomes Expiring Soon, and after the expiry date passes it becomes Expired. An Expired batch cannot be used or dispatched, but wastage can still be recorded. A batch becomes Empty when its balance reaches zero.

## 3.3 Supplier

| From | Event | To |
|---|---|---|
| (Start) | Add | Active |
| Active | Deactivate | Inactive |
| Inactive | Reactivate | Active |

## 3.4 Item

| From | Event | To |
|---|---|---|
| (Start) | Add | Active |
| Active | Deactivate [stock zero, no open orders] | Inactive |
| Inactive | Reactivate | Active |

An item can be deactivated only when its stock is zero and it has no open (Placed or Approved) orders.

---

# 4. Data Flow Diagram (DFD) Level 0

![DFD Level 0](
<img width="861" height="743" alt="DFD" src="https://github.com/user-attachments/assets/1e6538e5-32e3-4f77-91c0-92a5c40a47a4" />
)

The Level 0 DFD (context diagram) shows the whole system as one process, **0: Smart Agricultural Product Inventory Management System**, and the data that moves between the system and its three external entities.

| External entity | Data sent to the system | Data received from the system |
|---|---|---|
| **Farm Manager** | Item details, warehouse details, supplier details | Stock levels, alerts |
| **Warehouse Officer** | Stock record, selected batch, order decisions | Stock levels, batch suggestions, order details, alert notifications |
| **Distributor** | Order requests, cancel requests | Product list, order status |