
## 7.1 Overview of the User Interface:

The Smart Agricultural Product Inventory Management System has a user interface that was made to be simple so that it will be clean, and quite easy for people to use. It is designed as a responsive web application and also  it uses a more modern dark theme. The overall design relies on a dark background, and then it uses green for some highlights, white text for most things, and then a variety of other colors that are meant to indicate stock levels and also different alert statuses.  This particular setup really helps make the information easy to get through, and it assists users to quickly spot important updates when they come up. Also, the navigation menu itself adjusts depending on what a user’s role is within the system. For instance, a Farm Manager, or a Warehouse Officer, or perhaps a Distributor, those roles would only be able to view the pages and specific features that they have permission to access.

## 7.2 Key Screens and Their Functionalities:

### Screen 1: Authentication and Role-Based Login Screen
https://drive.google.com/file/d/19JF3DAVFCV7WpdWiv4Pe7KuCUsJApcWj/view?usp=sharing

Figure 7.1: Authentication and Role-Based Login Screen

For demo purposes,we have shown some   particular screen which also has some options for demonstration accounts built right in. So users  have choices for a Farm Manager, a Warehouse Officer, and also a Distributor. Clicking on any of these just automatically fills in the login details and easily can login . So  making it simpler for a quick look around the system without having to type.


When someone goes to log in, the system takes their username and password and authenticates them securely, which is very important. Once log in is successful, the user is  allowed to have the  appropriate dashboard. And what dashboard they see, depends on what role they have been assigned in the system. Here the user is  allowed to have the  appropriate dashboard. And what dashboard they see, depends on what role they have been assigned in the system.

### Screen 2: Role-Specific Summary Dashboard Screen

https://drive.google.com/file/d/1XykMg0nVMils6x0e-qLax2umeTChZJXl/view?usp=sharing

*Figure 7.2: Role-Specific Summary Dashboard Screen*

Dashboard is the default home screen that immediately opens after logging in. Here it features a personalized welcome header displaying the user’s full name, role title, and current date. Below the header, four dynamic statistic cards display live operational metrics tailored to that specific role like for the Farm Manager, it shows total catalog items, active warehouses, registered suppliers, and total usable stock; again for the Warehouse Officer, it highlights total usable inventory, active batches, pending distributor orders, and active alerts; also for the Distributor, it shows available products, product types, and active order counts. The screen also features a "Quick Actions" panel with one-click shortcut buttons to jump directly into common tasks (such as receiving stock or viewing alerts), as well as an interactive "How This System Works" guide that explains the complete agricultural supply chain workflow step by step.

### Screen 3: Item Catalog Management Screen

https://drive.google.com/file/d/1Mos2EVSWUFomZ2l90XiVbi12RBj-7ZGQ/view?usp=sharing

*Figure 7.3 (a): Item Catalog Management Dashboard*


https://drive.google.com/file/d/1lF7eu1wfjJXH8UDwnbAjU4rO3eXdd4FJ/view?usp=sharing

Figure 7.3(b): Add New Item Form

In that  screen, we can  see  that the Farm Manager can oversee all agricultural products and supplies in one place. Then the main table lays out key show  details for every entry, including all the item code, category, product type, available stock, unit of measurement, minimum stock level, and stock rotation method (FIFO or FEFO). Then to keep  all these things organized, the system separates daily farming supplies—like fertilizers and animal feed—from finished products ready for sale, such as tomatoes and milk. Because the supplies aren't sold directly, the system won't ask


for a selling price when adding or editing them;  so that field only appears for finished products.  So finally, if an item is no longer in use, the Farm Manager can simply deactivate it while keeping all of its historical records intact.

### Screen 4: Warehouses and Suppliers Directory Screen

https://drive.google.com/file/d/1rCSzFQJctgCfFgXc-0TissjXlxxPpmzI/view?usp=sharing

*Figure 7.4: Storage Facilities and Registered Suppliers Directory*

This screen is for warehouse and supplier information in one place. It is divided into 2 parts.Among them the left section displays registered warehouses with their locations and storage

https://drive.google.com/file/d/1oRTfLyz2W1P83fQ6kYChR5GmzyqiEmAv/view?usp=sharing

Figure 7.4(b): Add Warehouse Record Form


https://drive.google.com/file/d/1N_GJYOvhqK2nvvg1CDQ48CLtNiOgbTNq/view?usp=sharing

Figure 7.4(c): Add Supplier Record Form

types. For example, Cold Storage is used for recognizing products such as vegetables and dairy items, on the other hand Dry Storage is used for grains and fertilizers. In the right section,it displays supplier information, including phone numbers, office addresses, and the products they supply. Different colors are used to show whether a warehouse or supplier is active or inactive.

### Screen 5: Stock Levels and Batch Overview Screen

https://drive.google.com/file/d/19J4IZK8YO398z-fzi3bRCAmxtNn7ig_v/view?usp=sharing

*Figure 7.5:  Stock Levels and Batch Overview Screen*


In this screen , the Warehouse Officers can monitor available stock and manage individual batches. Also instead of showing all stock as one total amount, the system keeps track of each batch separately. Again at the top, summary cards show the total usable stock, expired stock, and number of active batches. Below these cards, also a table displays each batch's ID, warehouse location, receiving date, remaining quantity, and expiration date. This system also uses color indicators so that it could show stock conditions like

- Green indicates that the stock is in good condition.

- Amber indicates that a batch will expire within the next three days.

- And Red indicates that the batch has already expired.

Here Warehouse Officers can also use this screen to record daily stock usage and damaged products. Also when recording wastage, they can select the reason for the damage

### Screen 6: Stock Receiving and Batch Intake Screen

https://drive.google.com/file/d/1EidbrT5y0GvONB0N9exK6nifSsisQ9wC/view?usp=sharing

*Figure 7.6: Stock Receiving and Batch Intake Screen*

In this screen it allows Warehouse Officers to add newly received stock to the warehouse. Also when an officer selects an item, the system automatically identifies its measurement unit, such as kilograms or litres, and checks whether an expiration date is required. Also the form changes depending on where the stock comes from. If the stock comes from farm production, the officer needs to provide the field description and harvest date. On the other hand if it comes from a supplier, the officer must select an active supplier from the list.


For Fresh products that need proper storage follow the FEFO method, the expiration date is required. So it cannot be earlier than the receiving date. Also the system uses a unique transaction token so that it can prevent duplicate stock entries if the confirmation button is clicked more than once.

### Screen 7: Distributor Orders and FIFO/FEFO Dispatch Management Screen

https://drive.google.com/file/d/1DUZnFbgFvKxTPM56Dcr7L7zuMCMiN-vg/view?usp=sharing

*Figure 7.7: Distributor Orders and Dispatch Management Screen*

This screen allows Warehouse Officers to manage orders placed by the distributors. In the order table , it displays the order number, buyer name, requested products, total price, and current


order status.​ Then the available statuses are Pending, Approved, Dispatched, and Rejected.​ So when an order is approved, the officer can click the "Prepare Dispatch" button to open the stock allocation section.​ Again the system automatically suggests which batches should be used for dispatch like :​ FEFO (First Expired, First Out): Used for Fresh products that need proper storage such as tomatoes. The batch with the nearest expiration date is selected first.​ FIFO (First In, First Out): Used for non-Fresh products that need proper storage products. The batch received first is selected first.After checking the suggested batches, the officer can confirm the dispatch. Then the system updates all related stock quantities together. This ensures that an order is either fully dispatched or not dispatched at all.

### Screen 8: Centralized Inventory Alerts and Risk Monitoring Screen

https://drive.google.com/file/d/1r8sly2TLnBxkg0_Udn0yv_2dzvjh4Qqn/view?usp=sharing

*Figure 7.8: Centralized Inventory Alerts and Risk Monitoring Screen*

In this screen ,it helps users monitor important stock-related problems and updates. Again at the top, summary cards display the number of low-stock items, batches that will expire soon, and already expired batches. Here the alerts are divided into three main sections:


- Low-Stock Alerts: Shows items whose available stock has fallen below the minimum required level, along with the shortage amount.

- Soon-to-Expire Alerts: It shows batches that will expire within the next three days.

- Expired Stock Alerts: It shows expired batches that cannot be used for normal operations or dispatched. Also a red notification badge appears beside the Alerts tab when there are new unread notifications. When the user opens the Alerts screen and views the notifications, the system marks them as read and hides the badge. It appears again when new alerts are generated.

### Screen 9: Distributor Product Catalog and Order Placement Screen

https://drive.google.com/file/d/1CocH1mJhUhe6C2S6EW6bMaBzRMvHC91j/view?usp=sharing

*Figure 7.9: Distributor Product Catalog and Order Placement Screen*

This screen is designed for the distributors who want to purchase agricultural products from the farm. Distributors can view available finished products, such as crops and dairy items, with not only their prices but also available quantities . Only products available for sale are displayed here. Here internal farming supplies, such as fertilizers and animal feed, are not shown.

![Screenshot 12](github_wiki_ui_assets/page-16-image-1.png)

Also distributors can select the products they need, enter the required quantities, and add them to the shopping cart. The cart automatically calculates the total price as products are added. Also the system also checks stock availability and prevents distributors from placing orders for quantities greater than the available stock.

### Screen 10: Track My Order Screen

https://drive.google.com/file/d/11XuNMuO_9MCFwG2rB4wjyajeWTUuv5sO/view?usp=sharing

*Figure 7.10: Live Order Tracking and Verification Screen*

This is the screen that allows distributors to monitor the real-time fulfillment status of their orders. For privacy and data protection, the screen provides a secure search box requiring

![Screenshot 13](github_wiki_ui_assets/page-17-image-1.png)

both the unique Order Number and the matching Contact Phone Number entered during checkout. Also when submitted, the system displays a visual Order Progress Stepper showing the live order lifecycle: Placed, Approved, and Dispatched. Then if an order is rejected by warehouse staff, a prominent notice displays the specific rejection reason. Again below the status stepper, an itemized invoice table details the products, quantities, unit prices, and grand total. So in accordance with system requirements, if an order is still in the "Placed" or "Approved" stage, the screen provides a "Cancel Order" button allowing distributors to cancel their order prior to warehouse dispatch.
