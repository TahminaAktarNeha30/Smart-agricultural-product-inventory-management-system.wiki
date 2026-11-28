# 2. Software Design Specification (SDS)

This section presents the three core behavioral and architectural models of the **Smart Agricultural Product Inventory Management System**:

1. **Use Case Diagram**
2. **State Machine Diagrams**
3. **Context-Level Data Flow Diagram (DFD Level 0)**

Together, these models define system functionality, record lifecycle transitions, and data exchanges between the system and its users to ensure seamless management of perishable agricultural products.

---

## 2.1 Use Case Diagram

> 🔗 **[View Use Case Diagram (Google Drive)](https://drive.google.com/file/d/1B4c6RShEWzUk_FFZqj-VybcAV9EV0gwa/view?usp=drive_link)**

### Overview
* **Warehouse Officer:** Handles daily inventory operations—receiving incoming stock, recording internal usage and wastage, reviewing incoming orders, and dispatching shipments. During dispatch, the system automatically recommends optimal batches using **First-In, First-Out (FIFO)** or **First-Expired, First-Out (FEFO)** rules to prevent spoilage, while allowing manual batch overrides when necessary.
* **Farm Manager:** Oversees system setup and governance by managing the item catalog, warehouses, and suppliers.
* **Shared Visibility (Farm Manager & Warehouse Officer):** Both roles monitor live stock levels, inspect batch details, and track low-stock and expiry alerts.
* **Distributor:** Interacts with the customer-facing portal to browse available finished products, place orders, track order status, and cancel orders prior to dispatch.

---

### Use Case Narratives

#### UC-01: Receive Stock
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-03` |
| **Precondition** | User is logged in as a Warehouse Officer. An active item and warehouse exist. Supplier Purchase requires an active supplier. |
| **Trigger** | Goods arrive and the officer opens **Receive Stock**. |
| **Postcondition** | A new batch and receipt record are saved; the warehouse balance increases by the accepted quantity. |
| **Business Rules** | Each delivery generates a separate batch. Expiry classification uses the Bangladesh local date (`BST`); newly received batches do not automatically start as `Available` if already near or past expiry. |
| **NFRs** | `NFR-02`, `NFR-04`, `NFR-05`, `NFR-08`, `NFR-10`, `NFR-12` (Receipt token checks require a supplied token; duplicate batch IDs are also validated). |

* **Main Success Scenario:**
  1. Choose **Supplier Purchase** or **Farm Production** as the source.
  2. Select an active supplier, or enter the farm source description and harvest/production date.
  3. Select the item and warehouse; enter a positive quantity and receiving date.
  4. Enter an expiry date if required by the item category or FEFO rule.
  5. Submit the receipt. The system validates all fields, batch ID uniqueness, and any supplied transaction token.
  6. The system atomically saves the batch and receipt, increments stock, and displays confirmation.
* **Alternative Flows:**
  * **A1:** Missing fields, inactive selections, or invalid quantities at Steps 2–4 trigger an error; no stock is added.
  * **A2:** A required expiry date at Step 4 that is missing or earlier than the receiving date is rejected.
  * **A3:** An existing batch ID or previously used transaction token at Step 5 is rejected without duplicating stock increases.

---

#### UC-02: Record Input Usage
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-05A` |
| **Precondition** | User is logged in as a Warehouse Officer. A non-expired farming-input batch has a positive remaining quantity. |
| **Trigger** | The officer opens **Record Usage**. |
| **Postcondition** | The batch balance is reduced and a usage record is saved. A zero balance marks the batch as empty. |
| **Business Rules** | Usage logging applies strictly to farming inputs. Invalid requests leave balances unchanged. |
| **NFRs** | `NFR-02`, `NFR-03`, `NFR-04`, `NFR-05`, `NFR-08`, `NFR-10`, `NFR-12` (Duplicate-token protection applies when a token is supplied). |

* **Main Success Scenario:**
  1. Select the input batch (the associated warehouse is automatically resolved from the batch).
  2. Enter the quantity, usage date, and purpose.
  3. The system validates the item type, expiry status, and available balance.
  4. The system atomically saves the usage record and stock deduction, then displays confirmation.
* **Alternative Flows:**
  * **A1:** Finished products or expired batches cannot be issued for normal usage (Steps 1–3).
  * **A2:** Missing purpose, invalid quantity, or quantity exceeding remaining balance is rejected (Steps 2–3).
  * **A3:** A repeated submission with the same transaction token is rejected without a second deduction.

---

#### UC-03: Record Wastage
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-05B` |
| **Precondition** | User is logged in as a Warehouse Officer. An input or finished-product batch has remaining stock. |
| **Trigger** | The officer opens **Record Wastage**. |
| **Postcondition** | Batch balance is reduced and a wastage record is saved (logging officer, batch, warehouse, date, quantity, and reason). |
| **Business Rules** | No separate manager approval is required for large write-offs. A full write-off leaves the batch empty. |
| **NFRs** | `NFR-02`, `NFR-03`, `NFR-04`, `NFR-05`, `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Select the batch and review its warehouse and current balance.
  2. Enter the date, a positive quantity, and a reason (`spoilage`, `expiry`, `damage`, or `other`).
  3. The system validates the reason and checks the quantity against the remaining balance.
  4. The system atomically saves the wastage record and stock deduction, then displays confirmation.
* **Alternative Flows:**
  * **A1:** Expired stock remains eligible for wastage write-offs; this does not generate a sale record.
  * **A2:** Missing/invalid reasons or invalid quantities are rejected (Steps 2–3).
  * **A3:** Quantities exceeding the batch balance or duplicate transaction tokens are rejected without altering stock.

---

#### UC-04: Review Order
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-7C` |
| **Precondition** | User is logged in as a Warehouse Officer. An order exists with status `Placed`. |
| **Trigger** | The officer opens a placed order for review. |
| **Postcondition** | The order transitions to `Approved` or `Rejected` following a valid decision. |
| **Business Rules** | Order review neither reserves nor deducts stock. Approval does not guarantee sufficient stock at dispatch time. |
| **NFRs** | `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Open the orders list and select a `Placed` order.
  2. Review the order line items and relevant stock availability.
  3. Select **Approve** and submit the decision.
  4. The system updates the status to `Approved` and exposes it in order tracking.
* **Alternative Flows:**
  * **A1:** At Step 3, select **Reject** and enter a mandatory reason; the system saves `Rejected` status along with the reason.
  * **A2:** Submitting a rejection without a reason fails validation, keeping the order in `Placed` status.
  * **A3:** If the order is no longer `Placed` (e.g., cancelled by the distributor mid-review), the review action is blocked.

---

#### UC-05: Dispatch Order
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-7D`, `US-06` |
| **Precondition** | User is logged in as a Warehouse Officer. The target order exists and has status `Approved`. |
| **Trigger** | The officer selects an `Approved` order for dispatch. |
| **Postcondition** | All order lines are dispatched and stock is deducted once, or the dispatch fails with zero stock impact. |
| **Business Rules** | Partial dispatch is prohibited. Unit prices remain locked at the values saved when the order was placed. Automatic and manual batch selections are mutually exclusive alternatives; both undergo strict validation. |
| **NFRs** | `NFR-02`, `NFR-03`, `NFR-04`, `NFR-05`, `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Open the `Approved` order and review all product lines.
  2. Prepare batch allocations via automatic FIFO/FEFO suggestion (`UC-06`) or manual batch selection (`UC-07`).
  3. Confirm batch allocations for the entire order.
  4. The system revalidates order status, batch expiry dates, remaining balances, and allocated quantities.
  5. The system atomically commits all stock deductions, dispatch records, and `Dispatched` status, then displays confirmation.
* **Alternative Flows:**
  * **A1:** An order not in `Approved` status cannot be dispatched (Step 4).
  * **A2:** If any line cannot be fully allocated or contains an invalid allocation, dispatch is aborted; no stock is deducted and the order remains `Approved`.
  * **A3:** Duplicate confirmation requests for an already `Dispatched` order are rejected without repeating deductions.

---

#### UC-06: Suggest Batches using FIFO or FEFO
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-06` |
| **Precondition** | User is logged in as a Warehouse Officer and is preparing allocations for an `Approved` order. |
| **Trigger** | Automatic batch allocation is requested during dispatch preparation. |
| **Postcondition** | Suggested batch allocations and fulfillment metrics are displayed; stock balances and order status remain unchanged. |
| **Business Rules** | **FIFO:** Sort by receiving date, then batch ID. **FEFO:** Sort by expiry date, then receiving date, then batch ID (batches missing an expiry date are ordered after dated batches). |
| **NFRs** | `NFR-03`, `NFR-12` (Suggestions do not reserve stock and are revalidated upon final dispatch). |

* **Main Success Scenario:**
  1. Retrieve all batches matching each ordered item.
  2. Filter out expired batches and batches with zero remaining balance.
  3. Sort eligible batches according to the item's configured rotation rule (FIFO or FEFO).
  4. Accumulate allocations across one or more batches until the requested quantity is met.
  5. Display suggested batch IDs, warehouse locations, allocated quantities, and any shortfall.
* **Alternative Flows:**
  * **A1:** If eligible stock is insufficient, report the exact shortfall without deducting stock.
  * **A2:** The officer may switch to `UC-07` to construct a custom eligible allocation prior to dispatch.

---

#### UC-07: Select Batches Manually
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-06`, `US-7D` |
| **Precondition** | User is logged in as a Warehouse Officer. An `Approved` order is open for dispatch preparation. |
| **Trigger** | The officer opts for manual batch allocation instead of automatic suggestions. |
| **Postcondition** | A validated manual allocation is queued for dispatch. Selection alone does not deduct stock. |
| **Business Rules** | Manual selections must strictly satisfy item, expiry, and quantity eligibility rules. Manual selection serves as an alternative to—not a mandatory extension of—automatic suggestions. |
| **NFRs** | `NFR-02`, `NFR-03`, `NFR-04`, `NFR-12`. |

* **Main Success Scenario:**
  1. Review the required item and quantity for each order line.
  2. Manually assign specific batches and quantities per line.
  3. Submit the manual allocations alongside dispatch confirmation.
  4. The system validates all allocations before executing dispatch via `UC-05`.
* **Alternative Flows:**
  * **A1:** Selecting an expired or empty batch, entering an invalid/excessive quantity, or failing to match the exact order-line quantity blocks dispatch.
  * **A2:** The officer adjusts the allocation and resubmits; invalid attempts leave stock unchanged.

---

#### UC-08: View Alerts
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager or Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-8A`, `US-8B` |
| **Precondition** | User is logged in as Farm Manager or Warehouse Officer. Item minimum thresholds and batch expiry dates exist. |
| **Trigger** | The user opens or refreshes the **Alerts** view. |
| **Postcondition** | Active low-stock and expiry alerts are displayed without modifying inventory records. |
| **Business Rules** | Evaluated against the Bangladesh local date (`BST`). A batch expiring on the current date is classified as `Expiring Soon` rather than `Expired`. Alerts are in-app only (no SMS/email notifications). |
| **NFRs** | `NFR-03`, `NFR-12`. |

* **Main Success Scenario:**
  1. Aggregate usable stock for active items across all warehouses.
  2. Flag **Low Stock** alerts wherever total usable stock falls below the item's minimum threshold.
  3. Flag **Expiring Soon** alerts for non-empty batches expiring between today and three calendar days ahead (`0–3 days`).
  4. Flag **Expired** alerts for non-empty batches whose expiry date is earlier than today.
* **Alternative Flows:**
  * **A1:** Display an empty-state message if no active alerts exist.
  * **A2:** Refreshing after stock replenishment clears resolved low-stock alerts once usable stock meets or exceeds the minimum.
  * **A3:** Zero-balance batches generate no expiry alerts. Distributors are denied access to internal alerts.

---

#### UC-09: View Stock
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager or Warehouse Officer \| **Secondary:** None |
| **SRS Reference** | `US-04` |
| **Precondition** | User is logged in as Farm Manager or Warehouse Officer with permission to view internal stock. |
| **Trigger** | The user opens the **Stock Overview** screen. |
| **Postcondition** | Current stock balances are displayed without modifying data. |
| **Business Rules** | Zero-balance batches are hidden by default. Expired batches remain visible for auditing/wastage but are excluded from usable and dispatchable totals. |
| **NFRs** | `NFR-01`, `NFR-03`, `NFR-11`, `NFR-12`. |

* **Main Success Scenario:**
  1. Request the stock overview.
  2. Optionally filter results by warehouse or supported attributes.
  3. Display item, batch, and warehouse balances alongside aggregated totals, clearly separating usable and expired stock.
* **Alternative Flows:**
  * **A1:** Enabling the "include empty batches" toggle displays historical zero-balance batches.
  * **A2:** Display an empty-state message if no matching stock records exist.

---

#### UC-10: Manage Items
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager \| **Secondary:** None |
| **SRS Reference** | `US-01A`, `US-01B`, `US-01C` |
| **Precondition** | User is logged in as Farm Manager (an existing item is required for edit or status changes). |
| **Trigger** | The Manager opens the **Item Catalog**. |
| **Postcondition** | An item is created, updated, deactivated, or reactivated following valid input. |
| **Business Rules** | Historical transactions remain intact. Selling price updates apply only to future orders. Expiry-tracked items require expiry dates on incoming batches. Item reactivation is supported. |
| **NFRs** | `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Select **Add Item** and input name, category, type, unit, storage requirements, packaging details, minimum stock level, and FIFO/FEFO rotation rule.
  2. For finished products, enter a non-negative selling price.
  3. The system validates required fields, duplicate item names, and category rules.
  4. Save the new `Active` item and display confirmation.
* **Alternative Flows:**
  * **A1 (Edit):** Select an item, modify permitted fields, validate, and save. Unit changes are blocked once transactions exist for the item.
  * **A2 (Deactivate):** Permitted only when total remaining stock is zero and no `Placed` or `Approved` orders reference the item.
  * **A3 (Reactivate):** Transition an `Inactive` item back to `Active`.
  * **A4:** Missing required fields, duplicate names/categories, or negative prices block saving.

---

#### UC-11: Manage Warehouses
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager \| **Secondary:** None |
| **SRS Reference** | `US-02A` |
| **Precondition** | User is logged in as Farm Manager (an existing warehouse is required for edit or status changes). |
| **Trigger** | The Manager opens **Warehouses**. |
| **Postcondition** | A warehouse record is created, updated, or toggled between `Active` and `Inactive`. |
| **Business Rules** | `Inactive` warehouses cannot receive new stock. Historical records are preserved. Inter-warehouse transfers and automated capacity enforcement are out of scope. |
| **NFRs** | `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Select **Add Warehouse** and enter warehouse name, location, and storage type.
  2. The system validates required fields.
  3. Save the `Active` warehouse and display confirmation.
* **Alternative Flows:**
  * **A1 (Edit):** Select an existing warehouse and save permitted detail updates.
  * **A2 (Deactivate):** Blocked if any stock remains in the warehouse (including expired stock); otherwise sets status to `Inactive`.
  * **A3 (Reactivate):** Transitions an `Inactive` warehouse back to `Active`.
  * **A4:** Missing required creation fields block saving.

---

#### UC-12: Manage Suppliers
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager \| **Secondary:** None |
| **SRS Reference** | `US-02B`, `US-02C` |
| **Precondition** | User is logged in as Farm Manager (an existing supplier is required for edit or status changes). |
| **Trigger** | The Manager opens **Suppliers**. |
| **Postcondition** | A supplier is created, updated, deactivated, reactivated, or retrieved via search. |
| **Business Rules** | A single supplier may supply multiple catalog items. Deactivation preserves historical purchase receipts. |
| **NFRs** | `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Select **Add Supplier** and enter supplier name, phone number, address, and supplied items.
  2. The system validates required contact details.
  3. Save the `Active` supplier and display confirmation.
* **Alternative Flows:**
  * **A1 (Search):** Filter supplier records by name.
  * **A2 (Edit):** Save permitted updates to an existing supplier.
  * **A3 (Deactivate):** Set status to `Inactive`, hiding the supplier from new purchase receipts.
  * **A4 (Reactivate):** Restore an `Inactive` supplier to `Active` status.
  * **A5:** Missing name, phone, or address blocks creation.

---

#### UC-13: View Products
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Distributor \| **Secondary:** None |
| **SRS Reference** | `US-7A` |
| **Precondition** | User is logged in as a Distributor. |
| **Trigger** | The Distributor opens the **Available Products** catalog. |
| **Postcondition** | Active finished products with usable stock are displayed. |
| **Business Rules** | Farming inputs are excluded from the distributor catalog. Expired and zero-balance batches do not count toward available quantities. |
| **NFRs** | `NFR-03`, `NFR-11`, `NFR-12`. |

* **Main Success Scenario:**
  1. Request the distributor product list.
  2. The system filters for `Active` finished products with positive usable stock.
  3. Display product descriptions, units, selling prices, and available quantities.
* **Alternative Flows:**
  * **A1:** Display an empty-state message if no products have usable stock.

---

#### UC-14: Place Order
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Distributor \| **Secondary:** None |
| **SRS Reference** | `US-7B` |
| **Precondition** | User is logged in as a Distributor and selects one or more available finished products. |
| **Trigger** | The Distributor selects **Place Order**. |
| **Postcondition** | A `Placed` order is persisted and queued for Warehouse Officer review. |
| **Business Rules** | Placing an order does not reserve or deduct stock. Line-item selling prices are captured at order creation and remain immune to future catalog price edits. |
| **NFRs** | `NFR-02`, `NFR-08`, `NFR-10`, `NFR-12`. |

* **Main Success Scenario:**
  1. Select one or more finished products and specify quantities.
  2. Enter customer name and contact phone number.
  3. Submit the order.
  4. The system validates positive quantities against current usable stock.
  5. Snapshot current selling prices onto order lines, save the order as `Placed`, and return the generated order number.
* **Alternative Flows:**
  * **A1:** Missing customer name/phone, non-positive quantities, or quantities exceeding usable stock trigger an error without creating an order.
  * **A2:** Inactive items or farming inputs are rejected.

---

#### UC-15: Track Order
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Distributor \| **Secondary:** None |
| **SRS Reference** | `US-7E` |
| **Precondition** | User is logged in as a Distributor and holds a valid order number and matching phone number. |
| **Trigger** | The Distributor opens **Order Tracking**. |
| **Postcondition** | Matching order details and current status are displayed; records remain unchanged. |
| **Business Rules** | Lookup strictly requires both the order number and matching phone number (no account-wide order listing is exposed by the tracking service). |
| **NFRs** | `NFR-12`. |

* **Main Success Scenario:**
  1. Enter the order number and phone number.
  2. The system verifies that both values match an existing order record.
  3. Display the order details, current status, and rejection reason (if `Rejected`).
* **Alternative Flows:**
  * **A1:** Missing fields or mismatched credentials return a generic error without exposing order details.

---

#### UC-16: Cancel Order
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Distributor \| **Secondary:** None |
| **SRS Reference** | `US-7F` |
| **Precondition** | User is logged in as a Distributor and has retrieved a `Placed` or `Approved` order via order number and matching phone. |
| **Trigger** | The Distributor clicks **Cancel Order**. |
| **Postcondition** | The order transitions to `Cancelled`; inventory balances remain unchanged. |
| **Business Rules** | Post-dispatch returns are out of scope. Cancellation releases no stock because neither placement nor approval reserves inventory. |
| **NFRs** | `NFR-08`, `NFR-12`. |

* **Main Success Scenario:**
  1. Select **Cancel** and confirm the prompt.
  2. The system validates order ownership details and current status.
  3. Confirm the order is either `Placed` or `Approved`.
  4. Save `Cancelled` status and display confirmation.
* **Alternative Flows:**
  * **A1:** Orders in `Dispatched`, `Rejected`, or `Cancelled` status cannot be cancelled.
  * **A2:** Unmatched order/phone details return an error and leave the record unchanged.

---

#### UC-17: Log In
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager, Warehouse Officer, or Distributor \| **Secondary:** None |
| **SRS Reference** | `US-09A` |
| **Precondition** | An assigned user account exists and the login screen is accessible. |
| **Trigger** | The user opens the application or attempts to access a protected route. |
| **Postcondition** | An authenticated session is established and the user is routed to their role-specific dashboard. |
| **Business Rules** | Self-service account registration is out of scope. Authentication uses server-memory bearer tokens with an **8-hour session lifetime**. |
| **NFRs** | `NFR-12` (Passwords are stored exclusively as cryptographic hashes). |

* **Main Success Scenario:**
  1. Enter assigned username and password.
  2. Submit the login form.
  3. The system verifies credentials against the stored password hash.
  4. Issue a session token and load the role-appropriate dashboard and navigation menus.
* **Alternative Flows:**
  * **A1:** Empty fields trigger client/server validation messages.
  * **A2:** Unknown usernames and incorrect passwords return an identical generic invalid-credentials error without creating a session.
  * **A3:** Unauthenticated requests or cross-role access attempts to protected endpoints are denied.

---

#### UC-18: Log Out
| Attribute | Details |
| :--- | :--- |
| **Actors** | **Primary:** Farm Manager, Warehouse Officer, or Distributor \| **Secondary:** None |
| **SRS Reference** | `US-09B` |
| **Precondition** | The user holds an active authenticated session. |
| **Trigger** | The user clicks **Log Out**. |
| **Postcondition** | The session token is invalidated and the user is returned to the login screen; database records remain unchanged. |
| **Business Rules** | Logging out terminates only the active session without modifying user accounts or inventory state. |
| **NFRs** | `NFR-12`. |

* **Main Success Scenario:**
  1. Submit the logout request.
  2. The system invalidates the server-side session token.
  3. The client clears local session state and redirects to the login page.
* **Alternative Flows:**
  * **A1:** If the session has already expired, subsequent protected requests redirect to login.
  * **A2:** Reusing an invalidated token after logout is rejected.

---

## 2.2 State Diagrams

> 🔗 **[View State Machine Diagrams (Google Drive)](https://drive.google.com/file/d/1ZAlyOo-VSeYYex3P5eV2uSl-nRMZTJBU/view?usp=drive_link)**

The State Machine Diagrams illustrate how four core domain entities—**Order**, **Batch**, **Supplier**, and **Item**—transition across lifecycle states:

1. **Order State Lifecycle:**
   * Starts in **`Placed`** upon distributor submission while awaiting Warehouse Officer review.
   * Transitions to **`Approved`** if accepted (allowing pre-dispatch preparation) and terminates in **`Dispatched`** once shipped.
   * Alternatively, transitions from `Placed` to **`Rejected`** upon review failure, or from `Placed` / `Approved` to **`Cancelled`** if withdrawn by the distributor prior to shipment—both serving as terminal states.
2. **Batch State Lifecycle:**
   * Upon intake, the system evaluates the batch expiry date against the local date and assigns **`Available`**, **`Expiring Soon`**, or **`Expired`**.
   * **`Available`** batches transition to **`Expiring Soon`** within 3 days of expiration, directly to **`Expired`** if the date passes, or to **`Empty`** when fully consumed or dispatched.
   * **`Expiring Soon`** batches are prioritized under FEFO dispatch to reach **`Empty`** before expiring; once **`Expired`**, batches cannot be dispatched and transition to **`Empty`** only via wastage write-off.
3. **Supplier & Item State Lifecycles:**
   * Both entities initialize in **`Active`**, enabling stock receipts and distributor ordering.
   * Paused partnerships or out-of-season products transition to **`Inactive`** (preserving historical logs) and return to **`Active`** when reinstated.

---

## 2.3 Context-Level Data Flow Diagram (DFD Level 0)

> 🔗 **[View Context-Level DFD Level 0 (Google Drive)](https://drive.google.com/file/d/1GyA2sYODXYIutfC559ZhgSiict5PN6t4/view?usp=drive_link)**

The Context-Level Data Flow Diagram (**Process 0**) models the **Smart Agricultural Product Inventory Management System** as a single boundary interacting with three external user roles:

* **Farm Manager:**
  * **Inputs to System:** Supplier profiles, warehouse configurations, and item catalog definitions.
  * **Outputs from System:** Live stock levels and automated low-stock/expiry alerts to support procurement and replenishment planning.
* **Distributor:**
  * **Inputs to System:** New order submissions and pre-dispatch cancellation requests.
  * **Outputs from System:** Active finished-product listings with usable quantities and real-time order status updates (`Placed`, `Approved`, `Rejected`, `Dispatched`, `Cancelled`).
* **Warehouse Officer:**
  * **Inputs to System:** Stock receipt entries, internal usage/wastage logs, order approval/rejection decisions, manual/accepted batch allocations, and dispatch confirmations.
  * **Outputs from System:** Incoming order queues, automated FIFO/FEFO batch recommendations, real-time stock balances, and operational alerts.