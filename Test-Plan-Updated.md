## Introduction

### Purpose of the Document
This document outlines the testing strategy for the **Maryville Grocery Delivery Website**, focusing on confirming its essential features, user experience, performance, and real-time order tracking. The goal is to ensure the system functions properly in different situations, including edge cases, error handling, and system reliability under various loads.

### Test Plan Goals
The primary objective is to verify that the **Maryville Grocery Delivery Website** meets its functional requirements:

- Validate **user registration and login** functionalities for both customers and store owners.
- Ensure **store search and filtering** work properly.
- Validate **order placement and scheduling** for grocery deliveries.
- Validate **communication between customers and store owners** to guarantee a smooth user experience.
- Validate **order tracking, payment processing, and notification systems** for seamless operation.

## Constraints

- **Time & Resource Limitations**: Due to limited time and resources, non-functional testing (such as security and performance testing) might not be fully completed.
- **Third-Party Dependencies**: The system depends on external services like **Google SMTP (for email notifications) and payment gateways**. If these services experience downtime, functionality may be affected.
- **Database Constraints**: The use of **SQL for data storage** may impact system performance with large datasets or high concurrent users.

## References

- [Project Charter](https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Project-Charter-(Iteration-1))
- [Functional Requirements](https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Functional-Requirements-List-%E2%80%90-Final-%E2%80%90-Group-4)

---

# Features to be Tested

### **List of Functional Requirements**

| Feature | Requirement IDs |
|---------|----------------|
| **User Signup, Login, and Admin Login** | FR 1.1, FR 1.2, FR 1.3, FR 1.4, FR 1.5, FR 1.6 |
| **Adding, Editing, and Deleting Products (Admin)** | FR 2.1, FR 2.2, FR 2.3 |
| **Browsing Products** | FR 3.1, FR 3.2 |
| **Adding Products to Wishlist** | FR 4.1, FR 4.2 |
| **Placing an Order** | FR 5.1, FR 5.2 |
| **Tracking an Order** | FR 6.1 |
| **Updating Order Status** | FR 7.1 |

---

# Features Not to be Tested

| Feature | Requirement ID | Rationale |
|---------|---------------|-----------|
| **Leave a Review and Rating** | N/A | The system allows reviews but does not verify them. |
| **Live GPS Tracking Implementation** | FR 6.2 | UI testing can verify updates, but actual GPS tracking needs backend testing. |

---

# Testing Approach

### **Tools**
The following tools will be used for UI testing:

- **Selenium Framework/Tool** – Automates browser testing for front-end validation.
- **Selenium WebDriver** – Simulates user interactions with the grocery website.
- **Selenium WebDriver (Chrome)** – Executes UI tests on the Chrome browser.
- **ChromeDriver** – Ensures seamless execution of Selenium tests in Chrome.

### **Methods**
- **Automated UI Testing**: Ensure correct functionality of navigation, forms, and interactive elements.
- **Cross-Device Testing**: Validate that product browsing, order placement, and authentication work across different screen sizes.

---

# Test Deliverables

For each functional requirement, the following test cases will be created:

- **General Cases**: Validate common user actions (e.g., browsing products, placing orders, making payments).
- **Error Cases**: Test handling of invalid inputs (e.g., incorrect login credentials, incomplete order details).
- **Edge Cases**: Check system behavior with large product catalogs, high order volumes, and maximum payment amounts.

### **Pass/Fail Criteria**
- A test **passes** if the UI elements function correctly, display properly, and respond as expected to valid and invalid inputs.

---

# **Test Cases**

## **1. User Signup, Login, and Admin Login**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 1.1 | Test user registration with valid data | UI | Akanksha & Bhargav | Yes |
| FR 1.2 | Test login with valid admin data | UI | Akanksha & Praneeth | Yes |
| FR 1.3 | Test login with valid user credentials | UI | Akanksha & Varsha | Yes |
| FR 1.4 | Test user registration with invalid data | UI | Akanksha & Padma | Yes |
| FR 1.5 | Test login with incorrect user credentials | UI | Akanksha & Manichandra | Yes |
| FR 1.6 | Test login with incorrect admin credentials | UI | Akanksha & Bhargav | Yes |

---

## **2. Adding, Editing, and Deleting Products (Admin)**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 2.1 | Adding products to the store | UI | Akanksha & Praneeth | No |
| FR 2.2 | Editing products in the store | UI | Akanksha & Varsha | No |
| FR 2.3 | Deleting products from the store | UI | Akanksha & Padma | Yes |

---

## **3. Browsing Products by Category**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 3.1 | Browsing products by category | UI | Akanksha & Manichandra | Yes |
| FR 3.2 | Retrieving products by category and adding to cart | UI | Akanksha & Bhargav | Yes |

---

## **4. Adding Products to Wishlist**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 4.1 | Adding products to the wishlist | UI | Akanksha & Praneeth | Yes |
| FR 4.2 | Removing products from wishlist | UI | Akanksha & Varsha | Yes |

---

## **5. Placing an Order**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 5.1 | Shopping cart review and checkout process | UI | Akanksha & Padma | Yes |
| FR 5.2 | Order confirmation and delivery selection | UI | Akanksha & Manichandra | Yes |

---

## **6. Tracking an Order**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 6.1 | Tracking an order placed by the user | UI | Akanksha & Bhargav | Yes |

---

## **7. Updating Order Status**

| Requirement | Test Case Description | Test Type | Tester | Completed |
|------------|----------------------|----------|--------|-----------|
| FR 7.1 | Updating order status for the user | UI | Akanksha & Praneeth | Yes |

---

## **Conclusion**
This test plan ensures that the **Maryville Grocery Delivery Website** meets its functional requirements, providing a smooth and reliable grocery shopping experience for users.