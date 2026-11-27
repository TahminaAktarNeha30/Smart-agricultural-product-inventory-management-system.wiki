# CODE REVIEW TOOLS & FINDINGS

## Code Review Tool: ESLint

ESLint was used as a code review tool of Smart Agricultural Product Inventory Management System.

It is a static code analysis tool, meaning it analyses JavaScript source code without running the application. It helps developers to find possible errors, dead code and violations of coding standards.

For this project, we used ESLint to analyse the JavaScript files and report code quality issues. It tells you where each problem is located by giving the file name, line number and a short description of the problem.

The results were evaluated as to their impact on the code and what corrective action was needed.

ESLint helped us to find unnecessary code and possible maintainability issues in the project. The findings were recorded with screenshots and explanations, as well as the required corrective actions.

ESLint found unnecessary code and potential maintainability problems in the project. Screenshots and explanations were captured of what was found and what corrective action needs to be taken to improve the quality of the code.

---

## Code Review Findings

### Finding 1: Unused Warehouse Repository Import

**Issue Type:** Code Smell – Unused Variable

**Description of the Finding:**

The ESLint found the warehouseRepository variable imported in the orderService.js file but never used. This import is unnecessary and makes the code less clean and readable.

**Corrective Action:**

Removed unused import of warehouseRepository from the file as it is not used in current implementation. This helped in eliminating unnecessary code and making the code more readable.

https://drive.google.com/file/d/1xLns70EJnpoA_QqwDfhySdtcMGADHwHQ/view?usp=drive_link

### Finding 2: Use of Loose Equality Operator

**Issue Type:** Code Smell – Unsafe Comparison

**Description of the Finding:**

ESLint has detected that the loose equality operator (==) is used in the file stockService.js. The operator was used in a conditional statement to check the value of sourceType. Loose equality may do automatic type conversion, which can lead to unexpected comparison results.

**Corrective Action:**

Replaced loose equality operator (==) with strict equality operator (===) to correctly compare both the value and the data type.

https://drive.google.com/file/d/10FWCETzQ9rCQThsIfXKA2qyDNvJrnhel/view?usp=drive_link

### Finding 3: Unused Variables in Stock Service

**Issue Type:** Code Smell – Unused Variables

**Description of the Finding:**

stockService has 2 variables found by eslint.js that are declared but not used. These unused variables add unnecessary complexity to the code and make the code less readable.

**Corrective Action:**

If they are not required by the current implementation, remove the unused variable declarations. This will clean up the code and get rid of the ESLint warnings.

https://drive.google.com/file/d/18HulMrvlQU19sMM46tQEIYTJdkHcFIv2/view?usp=drive_link

### Finding 4: Zero Quantity Accepted During Stock Receipt

**Issue Type:** Bug – Incorrect Input Validation

**Description of the Finding:**

By controlled bug-injection testing, the quantity validation condition was changed from <= 0 to < 0. Therefore, the system allowed for a stock receipt with a quantity of zero. The current unit test, "zero quantity is rejected", caught this because the expected validation error was not thrown.

**Corrective Action:**

Change the validation condition to numQty <= 0 to exclude zero and negative quantities.

https://drive.google.com/file/d/1aKgE-b3AJDucyjquO8dg5rQP8tXxq78X/view?usp=drive_link

### Finding 5: Incorrect Wastage Reason Case Normalization

**Issue Type:** Controlled Bug Injection – String Handling

**Description of the Finding:**

In controlled bug-injection testing, the case normalization approach was shifted from toLowerCase() to toUpperCase(). So the valid reasons for wastage were not validated and were caught by the existing unit tests.

**Corrective Action:**

Wastage Reasons restored toLowerCase() to ensure wastage reasons match the lowercase allowed values.

https://drive.google.com/file/d/1lGXm8_xRF-3PgZFWgEDn5bC2fWpSSqJU/view?usp=sharing