# Architectural Pattern

## Layered Architecture

Our Smart Agricultural Product Inventory Management System uses a layered architecture, built with Node.js, Express and JavaScript. In simple words, we split the program into four layers. Each layer has one assigned task and each layer only talks to the layer directly below it, which keeps the code tidy and easy to understand.

## The Four Layers

| Layer | Where it is in the project | What it does |
|---|---|---|
| **1. Presentation layer** | `public/` folder (`index.html`, CSS, `js/` files) | This is what the user sees (frontend): the login page, forms, tables and alerts. It sends requests to the server. |
| **2. Request handling layer** | `src/routes`, `src/middleware`, `src/controllers` | It receives the request, checks who the user is (login) and what they are allowed to do (role), then passes the work to the assigned service. |
| **3. Business logic layer** | `src/services` | This holds all the rules of the system, such as quantity and expiry checks, FIFO/FEFO suggestions, order status changes, dispatch and alerts. |
| **4. Data access layer** | `src/dal` (database file and repositories) | This is the only part that reads and writes the data file (`data/db.json`) and also keeps backups. |

The shared values (user roles, order statuses, date and expiry helpers) are kept in `config/constants.js`. For storage we used a simple JSON file because the requirements do not ask for a specific database.

---

## Rationale

**Each part has its own job**
Receiving stock, using stock, wasting stock and dispatching orders each have their own service. Screen code never contains stock rules.

**Same rules everywhere**
Expiry and quantity checks are written once. As a result, usage, wastage, ordering and dispatch all follow the same rules.

**Easy to test**
The services can be tested without opening the browser. We do this with `npm test` (111 tests).

**Good for teamwork**
Four members can work on different features while using the same structure and coding style.

**Safe stock updates**
The database layer has a transaction function that saves several changes together or not at all. So stock can never become negative and an order can never be dispatched halfway.

**Security**
Passwords are stored hashed. Users log in with a token, and roles are checked on the server, not only hidden in the menu.

---

## How It Is Implemented

A request starts in the browser and moves down through the layers. The result then goes back up as JSON.

### 1. Presentation layer (`public/`)

- `index.html` is one page that holds the login screen and all the sections, such as dashboard, item catalog, warehouses and suppliers, stock view, receive stock, dispatch, alerts, distributor catalog and order tracking.
- `css/style.css` holds the design.
- `js/app.js` is the main controller of the browser app. It handles login and logout, remembers the logged-in user, shows the right menu tabs for the role and sends every request to the backend with the login token.
- The other `js/` files each handle one area:
  - `dashboard.js`: the dashboard.
  - `catalog.js`: items, warehouses and suppliers.
  - `inventory.js`: stock overview, receiving, usage and wastage.
  - `dispatch.js`: order review, batch allocation and dispatch.
  - `distributor.js`: the distributor's product list, order placing and order tracking.
  - `alerts.js`: alerts.
- This layer has no stock rules. It only shows data, takes form input and calls the API.

### 2. Request handling layer (`src/routes`, `src/middleware`, `src/controllers`)

- `server.js` starts Express, serves the `public/` folder and mounts the API routes.
- `src/routes/apiRoutes.js` maps each URL to a controller method. Login is the only public route. All other routes first pass through authentication.
- `src/middleware/auth.js` has two guards that run before a controller:
  - `authenticate` reads `Authorization: Bearer <token>`, finds the user and stores it in `req.user`. It returns 401 if the user is not logged in.
  - `requireRole` allows the request only if the user's role is allowed. It returns 403 if not.
- The roles used are Farm Manager, Warehouse Officer and Distributor.
- Controllers (`authController`, `itemController`, `warehouseController`, `supplierController`, `stockController`, `orderController`, `alertController`) read the request, call a service method and return JSON as `{ success, message, data }`. If the service throws an error, the controller returns the error message.

### 3. Business logic layer (`src/services`)

Each service holds the rules of one area and never reads files directly. It always asks a repository.

- `authService`: stores passwords as `salt:hash` using `scrypt`, creates a random token at login and finds the user from the token.
- `itemService` (F1): add, edit, deactivate and reactivate items.
- `warehouseService` and `supplierService` (F2): add, edit, deactivate and reactivate warehouses and suppliers.
- `stockService` (F3, F4, F5):
  - `receiveStock` registers a new batch.
  - `getStockOverview` shows stock grouped by item with a batch list. Empty batches are hidden unless requested, and expired batches are labelled and not counted as usable.
  - `recordUsage` and `recordWastage` reduce the batch balance, using a transaction token to block duplicate saves.
- `suggestionService` (F6): `suggestBatchesForItem` ranks batches using FIFO or FEFO.
- `orderService` (F7): place order, track order, cancel order, review order (approve or reject) and dispatch order.
- `alertService` (F8): `getSystemAlerts` builds the alerts for the user's role.

### 4. Data access layer (`src/dal`)

- `database.js` is the only code that reads and writes `data/db.json`.
  - `executeTransaction()` saves several changes together or not at all.
  - Data is written to a temporary file first and then renamed to `db.json`.
  - A backup is copied into `data/backups/` once per day.
- The repositories give each kind of data its own read and write methods: `itemRepository`, `warehouseRepository`, `supplierRepository`, `batchRepository`, `transactionRepository`, `orderRepository`, `userRepository`.

### 5. Shared configuration

`config/constants.js` holds the roles, order statuses and the Bangladesh date and expiry helpers used by all layers.