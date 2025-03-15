## Introduction  

### Purpose of the Document  
The testing strategy for the Maryville Grocery Delivery Website is outlined in this document, with focus on confirming its essential features, user experience, performance, and real-time order tracking. The goal of the strategy is to guarantee that the system functions properly in a variety of situations, such as edge cases, error handling, and system dependability under various loads.

### Summary of the goals of the Test Plan  
- Validate the functionality of core features, such as user authentication, product browsing, order placement, payment processing, real-time order tracking, and delivery status updates.
- Ensure backend (Node.js) and frontend (HTML, CSS, JavaScript) components function correctly, handling both valid and invalid inputs efficiently.
- Verify seamless integration of features while ensuring data accuracy, security, and system reliability.
- Test system reliability and performance under different scenarios.
- Validate the user account management processes, including sign-in, sign-out, and profile updates.

### Constraints  
- UI testing, integration testing, and data validation are the main areas of concentration for the testing.
- The application's frontend and backend are built with HTML, CSS, and JavaScript, respectively, and Node.js.
- The focus of testing will be on security, functionality, and a consistent user experience across various devices. 

## References  
- [Project Charter] (https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Project-Charter-(Iteration-1)) 
- [Functional Requirements] (https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Functional-Requirements-List-%E2%80%90-Final-%E2%80%90-Group-4) 
- [Use Cases](https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Use-Cases-(Iteration-2))

## Features  

### To Be Tested  


| Feature Description | List of Functional Requirements |
|----------------------|--------------------------------|
| User Authentication | FR 1.1, 1.2, 1.3, 1.4 |
| User login, sign-up | FR 1.1, 1.2, 1.3, 1.4 |
| Admin Login,, Entering details  | FR 1.7 |
| Selecting store, Browsing by category, Displaying list of products, Selecting category | FR 1.5, 1.6|
| Retrieving product details, Adding products to the cart | FR 1.6, 2.1 |
| Display items in the shopping cart, Navigating to the checkout page | FR 2.1, 2.2 |
| Retrieving payment options, Retrieving display address, Selecting delivery address| FR 3.1, 5.1 |
| Selecting payment method, Retrieving confirmation notification, estimated delivery information | FR 3.1, 5.3 |
| Navigate to orders section, Display active orders, Selecting order to track | FR 4.1, 5.2, 6.1 |
| Navigate to orders section, Display all active orders, Enter review text for reviews  | FR 5.2, 6.1, 6.2 |
| Select a rating, Submitting the review | FR 6.2, 6.3 |
| Add, Edit, Update and Delete Products | FR 1.8|
| Adding Products to wishlist, Removing products from wishlist | FR 9.1, 9.2, 9.3 |


## Not to Be Tested

| Feature Description | List of Functional Requirements | Rationale |
|----------------------|--------------------------------|-----------|
| Order Payment History | N/A | Not included in UI tests, requires visual validation. |
| UI/UX | N/A | Not covered by uI tests, requires dedicated performance testing. |


## Approach  

### Tools  
- The testing process will include UI testing using the following tools:
  - Selenium framework/tool for UI testing: Automate browser testing for front-end validation.
  - Selenium-webdriver: Automate user interactions with the grocery website.
  - Selenium-webdriver/chrome: Run UI tests on the Chrome browser.
  - Chromedriver: Execute Selenium tests in the Chrome browser environment.


### Methods  
  
#### UI Testing
- Perform automated UI tests to ensure proper functionality of navigation, forms, and interactive elements.
- Validate that product browsing, order placement, and user authentication work correctly across different devices and screen sizes.

## Test Deliverables  

For each functional requirement, the following will be created:  

- *Test Cases*:  
  - *General cases*: Validate typical user actions like browsing products, placing orders, and making payments. 
  - *Error cases*: Test handling of invalid inputs, such as incorrect login credentials or incomplete order details. 
  - *Edge cases*: Check system behavior with large product catalogs, high order volumes, and maximum payment amounts.
 
- *How It Will Be Tested*:  
  - The testing process will include UI testing using the following tools:
  - Selenium framework/tool for UI testing: Automate browser testing for front-end validation.
  - Selenium-webdriver: Automate user interactions with the grocery website.
  - Selenium-webdriver/chrome: Run UI tests on the Chrome browser.
  - Chromedriver: Execute Selenium tests in the Chrome browser environment.
  
- *Pass/Fail Criteria*:  
  - A UI test passes if the interface elements function correctly, display properly, and respond as expected to user interactions, including valid and 
    invalid inputs.

## Test Cases  

### Login and Signup Tests
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 1.1 | Navigate to Login page | UI (Selenium) | Padma |Yes |
| FR 1.1 | Enter Email & Password | UI (Selenium) | Akanksha |Yes |
| FR 1.1 | Click Submit | UI (Selenium) | Varsha |Yes |
| FR 1.2 | Enter Email & Password with incorrect details| UI (Selenium) | Akanksha |Yes |
| FR 1.2 | Click submit with incorrect details| UI (Selenium) | Mani Chandra |Yes |
| FR 1.3 | Navigate to Signup page| UI (Selenium) | Padma |Yes |
| FR 1.3 | Enter valid inputs | UI (Selenium) | Bhargav |Yes |
| FR 1.3 | Click submit| UI (Selenium) | Akanksha |Yes |
| FR 1.4 | Enter invalid email format | UI (Selenium) | Varsha |Yes |
| FR 1.4 | Enter mismatched passwords| UI (Selenium) | Akanksha |Yes |
| FR 1.4 | Submit with missing required fields| UI (Selenium) | Bhargav |Yes |
| FR 1.4 | Click submit| UI (Selenium) | Akanksha |Yes |

### Test the Admin Login Functionality
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 1.7 | Navigate to Admin Login | UI | Akanksha  |Yes |
| FR 1.7 | Enter Email & Password| UI | Praneeth |Yes |
| FR 1.7 | Click Submit | UI | Padma |Yes |

### Browse Products by Category
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 1.5 | Select a store from the available options. | UI | Praneeth |Yes |
| FR 1.5 | Navigate to the "Browse by Category" section.| UI | Padma |Yes |
| FR 1.5 | Retrieve and display a list of product categories from the inventory system. | UI | Mani Chandra|Yes |
| FR 1.6 | Select a specific category (e.g., Fruits). | UI | Bhargav |Yes |
| FR 1.6 | Retrieve product details (images, costs, descriptions) for the selected category.| UI | Varsha |Yes |
| FR 2.1 | Add selected products to the cart programmatically. | UI | Akanksha |Yes |


### Place an order
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 2.2 | Retrieve and display items in the shopping cart.| UI | Akanksha |Yes |
| FR 2.1 | Navigate to the checkout page. | UI | Akanksha |Yes |
| FR 3.1 | Retrieve and display address and payment method options.| UI | Akanksha |Yes |
| FR 5.1 | Select a delivery address programmatically. | UI | Akanksha |Yes |
| FR 3.1 | Select a payment method programmatically. | UI | Akanksha |Yes |
| FR 5.3 | Retrieve confirmation notification with estimated delivery time from the system. | UI | Akanksha |Yes |

### Track an Order 
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 4.1 | Navigate to the "Orders" section| UI | Praneeth |Yes |
| FR 5.2 | Retrieve and display all active order | UI | Varsha |Yes |
| FR 4.1 | Select a specific order to track . | UI | Bhargav |Yes |

### Leave a Review
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 6.1 | Navigate to the "Orders" section of the website | UI | Akanksha |Yes |
| FR 6.1 | Retrieve and display all active orders. | UI | Padma |Yes |
| FR 6.2 | Select a specific order to track . | UI | Praneeth |Yes |
| FR 6.2 | Enter review text and select a rating. | UI | Mani Chandra |Yes |
| FR 6.3| Click submit review | UI | Varsha |Yes |

### Update Order Status
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 6.1 | Navigate to the "Orders" section of the website | UI | Akanksha |Yes |
| FR 6.1 | Retrieve and display all active orders. | UI | Padma |Yes |
| FR 6.2 | Select a specific order to track . | UI | Praneeth |Yes |
| FR 6.2 | Enter review text and select a rating. | UI | Mani Chandra |Yes |
| FR 6.3| Update order status | UI | Varsha |Yes |

### Add, Edit, Update and Delete Products
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 1.8 | Navigate to the "Products" section of the app. | UI | Akanksha |Yes|
| FR 1.8 | Retrieve and display all products data. | UI | Padma |Yes |
| FR 1.8 | Select a specific product and edit the products data . | UI | Praneeth |Yes |
| FR 1.8 | Enter product data like name, quantity, price, stock and product image and Click add product | UI | Mani Chandra |Yes |
| FR 1.8 | Select a specific product and delete the products data .w | UI | Varsha |Yes |

### Adding products to wishlist in User dashboard
| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
|------------|----------------------|----------|--------------------|-----------|
| FR 9.1 | Navigate to the "Products" section of the app | UI | Akanksha |No |
| FR 9.2 | Retrieve and display all products data. | UI | Padma |No |
| FR 9.2 | Select a specific product and select add to wishlist button . | UI | Praneeth |No |
| FR 9.2 | Select wishlist button in navigation| UI | Mani Chandra |No |
| FR 9.3| Select remove product from wishlist | UI | Varsha |No |




