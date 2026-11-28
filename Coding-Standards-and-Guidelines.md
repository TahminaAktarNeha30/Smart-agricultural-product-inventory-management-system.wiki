# 5. Coding Standards And Guidelines

The project uses JavaScript for both the browser interface and the Express backend. Our team having shared coding practices allows our team to read and review and stay in touch with their peers. This section explains the practices found in the current code, with examples from the project. The current version stores its records in `data/db.json`.

## 5.1 Meaningful names and shared constants

In our project, variables and methods use camelCase, classes use PascalCase, and shared constants use UPPER_SNAKE_CASE. Names such as `remainingQuantity` and `transactionToken` are self-explanatory. Roles, rotation rules and order states are kept in `config/constants.js` which can be reused throughout the application.

*Source: `config/constants.js`*

```javascript
const ORDER_STATUS = {
  PLACED: 'Placed',
  APPROVED: 'Approved',
  REJECTED: 'Rejected',
  DISPATCHED: 'Dispatched',
  CANCELLED: 'Cancelled'
};
```

Using shared constants helps avoid spelling mistakes in order states. New code should reuse these values. Some existing conditions still use literal strings, so the convention has not yet been applied everywhere.

Controller, service and repository filenames also use camelCase.js, such as `itemController.js`, `stockService.js` and `itemRepository.js`. This convention is documented in `resources/Coding, Conventions, and Guidelines.md`.

## 5.2 Consistent declarations and formatting

Most files use two space indentation, single quotes, semicolons and braces. `const` is for values that will never be reassigned. `let` is for values that will change. ESLint checks these rules: It does not currently enforce indentation or quoting style, so these also need to be checked during review.

*Source: `eslint.config.js`*

```javascript
const commonRules = {
  'no-unused-vars': 'warn',
  'no-undef': 'error',
  eqeqeq: 'error',
  'no-var': 'error',
  'prefer-const': 'warn'
};
```

## 5.3 Separate request handling from business rules

Each layer has a particular role. Controllers accept requests and send back responses. Services implement inventory rules. Repositories under `src/dal/` read & save records. By separating these jobs, a feature is easier to modify and test.

*Source: `src/controllers/itemController.js`; line wrapping adjusted*

```javascript
create(req, res) {
  try {
    const created = itemService.addItem(req.body);
    res.status(201).json({
      success: true,
      message: 'Item created successfully.',
      data: created
    });
  } catch (err) {
    res.status(400).json({ success: false, message: err.message });
  }
}
```

Here, the controller calls `itemService.addItem()` to process the submitted item. The service validates the data and calls the repository to persist it. HTTP 201 is returned on a successful request. If validation fails, HTTP 400 is returned with a message describing what was wrong.

For grouped stock changes, `stockService.js` and `orderService.js` also call the DAL transaction wrapper directly. So the real implementation is using both repositories and the shared method `executeTransaction()` for data access.

## 5.4 Validate before changing stored data

The server checks the input and then updates stored records. Requests can hit the API without going through the form, so form checks are not enough. Stock receiving checks that the quantity is positive. Item creation checks that the required details are provided such as the unit, storage requirements, packaging and selling price.

*Source: `src/services/stockService.js`; line wrapping adjusted*

```javascript
const numQty = Number(quantity);
if (isNaN(numQty) || numQty <= 0) {
  throw new Error(
    'Receipt quantity must be a positive number greater than zero.'
  );
}
```

This check discards zero, negative values and NaN. It does not exclude Infinity. Adding `Number.isFinite()` and checking input types would make the validation stronger.

## 5.5 Reuse shared expiry and alert rules

The services reuse `getExpiryStatus()` so that expiry is handled in one place. It uses the Bangladesh-date helper and 3 day alert window. A batch is expired only if the current day is later than its expiry date. A low-stock alert appears when usable stock falls below the minimum level.

*Source: `config/constants.js`*

```javascript
if (todayBD > expiryDateStr) {
  return 'EXPIRED';
}
// If expiry date is between today and today + 3 calendar days inclusive -> EXPIRING_SOON
if (expiryDateStr >= todayBD && expiryDateStr <= threeDaysAhead) {
  return 'EXPIRING_SOON';
}
return 'ACTIVE';
```

## 5.6 Make batch suggestions deterministic

Expired batches or those with no remaining stock available will not be part of batch suggestions. FIFO by date received, then batch ID. FEFO stands for First-Expired, First-Out. These tie breakers are used to keep the suggestions in sync if two batches have the same date.

*Source: `src/services/suggestionService.js`; excerpt inside the FEFO comparator*

```javascript
const expA = a.expiryDate || '9999-12-31';
const expB = b.expiryDate || '9999-12-31';
if (expA !== expB) {
  return expA.localeCompare(expB);
}
// Confirmation 4: Tie-breaker 1 -> earlier receiving date
const recA = a.receivingDate || '';
const recB = b.receivingDate || '';
if (recA !== recB) {
  return recA.localeCompare(recB);
}
// Confirmation 4: Tie-breaker 2 -> batch ID
return a.id.localeCompare(b.id);
```

A suggestion may include several batches if one batch does not suffice for an order. An officer can take any other eligible batch but dispatch has to check expiry date and available quantity.

## 5.7 Group related writes and check repeated submissions

Related changes are grouped through `Database.executeTransaction()` keeps all changes in one bunch. It loads the saved records into an object. Then it changes. Only returns the result only after the callback is executed. If the callback throws, nothing gets saved.

*Source: `src/dal/database.js`*

```javascript
executeTransaction(changeFunction) {
  const copy = this.read();
  const result = changeFunction(copy); // may throw -> nothing saved
  this.write(copy);
  return result;
}
```

If a receipt contains a transaction token, the service will check whether the transaction token has already been used before adding the batch and receipt record. Dispatch also checks whether the order has already been dispatched, preventing a second deduction for the same confirmed order.

*Source: `src/services/stockService.js`; line wrapping adjusted*

```javascript
if (transactionToken && state.transactions.some(
  t => t.id === transactionToken
)) {
  throw new Error(
    'Duplicate submission detected. This receipt was already confirmed.'
  );
}
```

The write method writes to a temporary file and renames it. This allows for grouped updates in the current synchronous JSON app. It's not a SQL transaction or a cross process lock. Tokens must also be supplied for checks on duplicate receipts. Stronger protection would be needed for multiple server processes writing concurrently.

## 5.8 Enforce permissions on the server

Protected requests are first passed through authentication and role checks before reaching a controller. The present application is using bearer sessions. Hiding a menu tab is purely a frontend convenience, the API needs to deny actions that a role cannot perform as well.

*Source: `src/middleware/auth.js`*

```javascript
function requireRole(...allowedRoles) {
  return (req, res, next) => {
    if (!allowedRoles.includes(req.user.role)) {
      return res.status(403).json({
        success: false,
        message: `Access denied: the ${req.user.role} role cannot do this action.`
      });
    }
    next();
  };
}
```

`apiRoutes.js` uses authenticate first before the protected routes. For example, internal alerts have restricted access only to Farm Manager or Warehouse Officer. The demo role switcher and demo credentials are for demonstration purposes only and should not be regarded as production security measures.

## 5.9 Reuse the frontend API request helper

The frontend modules request likewise with `App.apiRequest()`. It adds the token and sends the json and deals with error responses. browser requests are using async/await. The JSON repository read and write operations are synchronous, and hence not called asynchronous database operations.

*Source: `public/js/app.js`; excerpt from `App.apiRequest()`*

```javascript
const response = await fetch(url, config);
const data = await response.json();
```

*Source: `public/js/app.js`; later excerpt from the same method*

```javascript
if (!response.ok) {
  throw new Error(data.message || `HTTP error ${response.status}`);
}
return data;
```

When a protected request returns HTTP 401, the helper clears the session. Controllers return useful messages for failed operations and the final error handler in `server.js` returns a generic HTTP 500 message for unhandled exceptions.

## 5.10 Preserve historical business meaning

Once there are transactions, you can't change an item's unit, because that would change the meaning of old quantities. The selling price at the time of the order is also stored for each order line. So later catalog price changes therefore do not change the price of that order.

*Source: `src/services/orderService.js`*

```javascript
const unitPrice = item.sellingPrice;
const lineTotal = Number((unitPrice * numQty).toFixed(2));
orderTotal += lineTotal;
```

This calculation is done with JavaScript numbers, and rounds the line total to 2 decimal places. The current code does not store prices as integer paisa, or use a decimal arithmetic library.

## 5.11 Document intent and isolate configuration

JSDoc comments describe what a method does, what inputs it takes, what it returns, and when it can fail. Many of the service comments also refer to the related SRS story. Comments should state what the business rule is, or some useful assumption, not state an obvious statement. Section 6 describes how these comments turn into documentation pages.

*Source: `src/services/orderService.js`*

```javascript
/**
 * US-7E: Shows an order only when order number AND phone number both match.
 *
 * @param {string} orderNumber - Order number.
 * @param {string} phone - Phone used when ordering.
 * @returns {*} The matching order.
 * @throws {Error} If either value is missing or they do not match.
 */
```

Business rules are separate from environment-specific settings. `database.js` reads `DB_PATH` so tests can use a temp data file. `server.js` reads `PORT`. This one uses JSON storage, it does not use the SQLite setup from the previous prototype.

*Source: `src/dal/database.js`; line wrapping adjusted*

```javascript
const DB_PATH = process.env.DB_PATH ||
  path.join(__dirname, '../../data/db.json');
```

## 5.12 Check standards with ESLint

Be sure to run `npm run lint` in the project root before submitting a change. ESLint has separate configurations for backend files and everything else (browser scripts and Jest tests). For the browser, the `no-unused-vars` rule is disabled because the modules are sometimes invoked by HTML event handlers.

```bash
npm run lint
```

ESLint will search for... undefined variables, unused variables, var usage, and loose equality comparisons. The team must review the output and fix any issues raised prior to committing changes. It is okay for warnings to exist (without failing the current lint command), but you should still check them.

The unused imports listed in the earlier lint results have been removed from the supplied project files.

## 5.13 Git conventions and automated checks

The repository guidelines are to use feature branches off of develop. Changes are reviewed in a pull request into develop, then develop is merged into main for a release. Commit messages include prefixes like feat, fix, test, docs, and refactor. For instance:

```bash
git commit -m "docs(jsdoc): add service class docs"
```

The CI configuration in `.github/workflows/ci.yml` runs `npm ci`, `npm run lint` and `npm test` on Node.js 18.x and 20.x. It's triggered on pushes to main or develop branches, and on pull requests against those branches. This is the configured workflow. You have to check that a GitHub Actions run is successful on your own. The workflow currently does not execute `npm run docs`.