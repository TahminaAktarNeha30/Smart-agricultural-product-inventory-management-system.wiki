# UNIT TESTING: TEST COVERAGE AND QUALITY

## Representative Unit Test Cases:

The project consists of unit tests for various functionalities of the Smart Agricultural Product Inventory Management System. The test cases are categorized into four types to demonstrate the quality of the testing.

### Normal Cases:

These test cases check if the system works its expected functionality with correct inputs.

<table>
  <thead>
    <tr>
      <th>Test Case</th>
      <th>What it verifies</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Stock Receiving</td>
      <td>confirms the successful creation of a new stock batch using the specified quantity.</td>
    </tr>
    <tr>
      <td>Stock Usage</td>
      <td>confirms that after stock usage, the remaining stock balance appropriately drops.</td>
    </tr>
    <tr>
      <td>Item Management</td>
      <td>confirms that the catalog can be updated with accurate item information.</td>
    </tr>
    <tr>
      <td>Order Placement</td>
      <td>confirms that placing a legitimate order is possible.</td>
    </tr>
  </tbody>
</table>

### Boundary Conditions:

The behavior of the system at the boundaries of permissible input values is confirmed by these test cases.

<table>
  <thead>
    <tr>
      <th>Test Case</th>
      <th>What it verifies</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Minimum Positive Quantity</td>
      <td>confirms the acceptance of a small positive stock quantity, like 0.001.</td>
    </tr>
    <tr>
      <td>Exact Stock Usage</td>
      <td>confirms that the remaining balance is zero after using all of the stock.</td>
    </tr>
    <tr>
      <td>Minimum Stock Threshold</td>
      <td>confirms that a low-stock alert is not triggered by stock that is precisely equal to the minimum threshold.</td>
    </tr>
    <tr>
      <td>Below Minimum Threshold</td>
      <td>confirms that an alert is triggered when stock falls below the minimum threshold.</td>
    </tr>
  </tbody>
</table>

### Invalid Inputs:

<table>
  <thead>
    <tr>
      <th>Test Case</th>
      <th>What it verifies</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Invalid Stock Quantity</td>
      <td>confirms that quantities that are zero or negative are rejected.</td>
    </tr>
    <tr>
      <td>Missing Wastage Reason</td>
      <td>confirms that there must be a reason for the creation of a waste record.</td>
    </tr>
    <tr>
      <td>Invalid Wastage Reason</td>
      <td>confirms the rejection of reasons not on the approved list.</td>
    </tr>
    <tr>
      <td>Insufficient Stock</td>
      <td>confirms that when the requested quantity is greater than the stock that is available, a stock operation is rejected.</td>
    </tr>
    <tr>
      <td>Invalid Login Credentials</td>
      <td>confirms that attempts to log in using the wrong credentials are denied.</td>
    </tr>
  </tbody>
</table>

### Exceptional Situations:

These test cases confirm whether the system prevents inconsistent operations and manages odd circumstances.

<table>
  <thead>
    <tr>
      <th>Test Case</th>
      <th>What it verifies</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Duplicate Stock Receiving</td>
      <td>Verifies that confirmation of the same stock does not create duplicate batches.</td>
    </tr>
    <tr>
      <td>Duplicate Wastage Confirmation</td>
      <td>Ensures that multiple stock deductions do not occur as a consequence of repeated confirmations.</td>
    </tr>
    <tr>
      <td>Repeated Order Dispatch</td>
      <td>Verifies that an order already dispatched cannot be deducted from stock again.</td>
    </tr>
    <tr>
      <td>Insufficient Stock After Approval</td>
      <td>Make sure that after the order has been approved, dispatch is blocked if there is insufficient stock.</td>
    </tr>
    <tr>
      <td>Multi-line Order Failure</td>
      <td>Prevents stock from being deducted from other order lines if the dispatch fails.</td>
    </tr>
  </tbody>
</table>

## Test Execution Results:

Jest is used to run the unit tests and measure code coverage for the project.

### Initial Test Execution:

While running the tests 5 test cases did fail from a total of 111. Mainly these were to do with stock losses and despatch. 106 test cases were successful.

https://drive.google.com/file/d/1AZQslV-CcIe1k3x5xjrRvdmv6HfcFO1g/view?usp=sharing

### Final Test Execution:

The tests were rerun after the relevant source code and test conditions were reviewed. All test cases passed successfully this time.

The test execution results are as follows:

- Test Suites: 8 total, 8 passed
- Tests: 111 passed, 111 total
- Tests Failed: 0
- Execution time : 5.661 seconds

https://drive.google.com/file/d/19cHa-d8m4OhRTXxpmHxsLj1lYeG3v3Sy/view?usp=sharing

## Test Coverage Analysis:

The Jest coverage report reports on the percentage of the source code executed during the unit tests.

https://drive.google.com/file/d/1zvJ4muGdwWzG6NUiM0jr5zrIxaSmFokq/view?usp=sharing

The test results show that there was 70.89% statement and 73.50% line coverage. There was 81.07% statement coverage and 83.82% line coverage for the service layer. Configuration and authentication middleware had 100% coverage. However, the controller layer has relatively low coverage, indicating that additional tests are needed to improve its coverage.