
# 8. Nielsen's Usability Heuristics Evaluation:

## 8.1 Tools and Plugins Used for Evaluation

Here several tools and browser extensions were used to check the usability, accessibility, and performance of the user interface.

### 1. Google Lighthouse (Chrome DevTools):

Here Google Lighthouse was used to check the overall performance and accessibility of the application. Also it helped identify issues related to text contrast, button sizes, interactive elements, and page loading speed.

### 2. axe DevTools Browser Extension:

This is the tool that was used to find accessibility problems in the application. It helped identify form fields without proper labels and check whether users could navigate modal windows using a keyboard.

### 3. WAVE Web Accessibility Evaluation Tool:

Here WAVE was used to check the page structure, heading order, reading flow, and color contrast. It also helped ensure that important information was not communicated through colors alone.

### 4. Colour Contrast Analyser (CCA) and Stark Plugin:

These tools were used to check the contrast between text, status badges, and the dark background. Its aim was to make sure that text is easy to read and follows the recommended contrast ratio of 4.5:1 for normal text.

### 5. ESLint Code Quality Tool:

ESLint was used to check the quality and structure of the JavaScript code that was used here. It helped identify coding problems, broken event listeners, and possible errors in the application.

## 8.2 Evaluation Against Nielsen's 10 Usability Heuristics:

### 1. Visibility of System Status

The system always tries to keep users informed about what is happening and shown to them. For example, when an item is saved, an order is approved, or an error occurs, a notification message appears at the top of the screen. Also the Alerts tab also displays a red notification badge when new unread alerts are available. After the user visits the Alerts screen, the badge disappears because the alerts are marked as read. So this helps users understand whether their actions have been completed successfully.

### 2. Match Between System and the Real World

The system uses simple and familiar words related to agriculture and warehouse management. Instead of using complicated technical terms, it uses words such as Farm Production, Greenhouse Plot, Cold Storage, and Dry Storage. So it also uses common inventory methods such as FIFO and FEFO. Dates are calculated according to Bangladesh Standard Time (UTC+6). For that these features make the system easier for farm managers and warehouse officers to understand and use.

### 3. User Control and Freedom

In that system it will allows users to cancel or close an action whenever needed. For example, forms such as Add Item, Usage, Wastage, and Dispatch include a close (✕) button and a Cancel button. Users can also click outside the modal window to close it. So this gives users more control and helps them avoid unwanted actions.

### 4. Consistency and Standards

Here the same design and color styles are used throughout the application to keep everything consistent. For example:

1. Its Green buttons are used for saving and confirming actions.

2. And Grey buttons are used for cancelling or closing actions.

3. Also Red buttons are used for important or destructive actions, such as deactivating an item or rejecting an order.

Here the status colors are also consistent. So, Green represents active or usable stock, amber represents warnings, and red represents expired or depleted stock. So this is what helps users understand the system without learning a different design for every page.

### 5. Error Prevention

The system tries to prevent mistakes before users submit a form. For example, when a user selects a perishable item while receiving stock, the expiration date becomes mandatory. The system also prevents users from entering an expiration date earlier than the receiving date. So a unique transaction token helps prevent duplicate stock entries caused by repeated clicks. During order dispatch, the confirmation button is disabled if the available stock is not enough to complete the entire order. These features help the users to reduce common mistakes during inventory operations.

### 6. Recognition Rather Than Recall

The system displays important information directly on the screen so that users do not need to remember everything. For example, when a Warehouse Officer selects an item in the receiving form, the system automatically displays its measurement unit, such as kilograms or litres. Similarly, again before dispatching an order, the system shows the selected batches, expiration dates, and allocated quantities. This allows officers to check all the information before confirming the dispatch.

### 7. Flexibility and Efficiency of Use

The system is designed to be useful for not only new users but also experienced users. For demonstration purposes, the login screen provides one-click demo account options so that automatically fill in the login information. So the stock management screen also includes warehouse filters and an option to show or hide empty or depleted batches. These features help Warehouse Officers find the information they need more quickly, especially when there are many stock records.

### 8. Aesthetic and Minimalist Design

The application uses a simple and aesthetic design without unnecessary information or visual elements.

Again related information is organized into separate cards and sections. Important details, such as available stock and low-stock alerts, are displayed in summary cards at the top of the page. Here the dark background, clear text, and proper spacing make the interface easier to read and help users focus on important information.

### 9. Help Users Recognize, Diagnose, and Recover from Errors

The system also provides clear error messages to help users understand what went wrong and how to correct it easily. For example, if a Warehouse Officer tries to dispatch an expired batch, the system will display a message which explains that the batch has already expired and cannot be dispatched. Also the login screen also includes a Show/Hide password option. This helps users check their passwords so that they can correct typing mistakes before submitting the form. These features make it easier for users to understand and recover from errors easily.

### 10. Help and Documentation

The system provides helpful instructions directly on the forms and dashboard pages.

For example, the expiration date field includes a message explaining that it is required for easily spoiled items and FEFO-based stock management. It also reminds users that the expiration date must be on or after the receiving date. Each page also includes a short description below its title to explain the purpose of that section. This helps new users understand how to use the system so that they dont need a separate manual for every feature.

## 8.3 Summary of Usability Enhancements

The usability evaluation using Google Lighthouse, axe DevTools, WAVE, Colour Contrast Analyser, and ESLint helped identify ways to improve the system's interface and overall user experience. The system includes clear status indicators, role-based access, simple navigation, input validation, and helpful error messages. These features make the application easier to understand and use. Overall, the design helps Farm Managers, Warehouse Officers, and Distributors manage agricultural products and inventory more easily while reducing common mistakes and improving daily operations.
