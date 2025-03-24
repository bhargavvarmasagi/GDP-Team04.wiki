 

## Introduction  

### Purpose of the Document  
The testing strategy for the **Maryville Grocery Delivery Website** is outlined in this document, with a focus on confirming its essential features, user experience, performance, and real-time order tracking. The goal of the strategy is to guarantee that the system functions properly in a variety of situations, such as edge cases, error handling, and system dependability under various loads.  

### Summary of the Goals of the Test Plan  

The primary objective of this document is to verify that the **Maryville Grocery Delivery Website** meets its functional requirements:  

- Validate **user registration and login** functionalities for both users and store owners.  
- Ensure the **store search and filtering** work properly.  
- Validate **order placement and scheduling** for grocery deliveries.  
- Validate **communication between customers and store owners** to guarantee a smooth and error-free user experience.  
- Validate **order tracking, payment processing, and notification systems** to ensure easy operation.  

---

## Constraints  

- **Limitations in Time and Resources:** Non-functional testing, including security and performance testing, might not be finished because of a lack of time and resources for development.  
- **Third-Party Service Dependencies:** The system depends on third-party services like **Google SMTP** for email alerts and **payment gateways**. If these services go down, it might affect functionality.  
- **Database Constraints:** Large datasets or a high number of concurrent users may impact system performance because SQL is used for data storage.  

---

## References  

- [Project Charter](https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Project-Charter-(Iteration-1))  
- [Functional Requirements](https://github.com/bhargavvarmasagi/GDP-Team04/wiki/Functional-Requirements-List-%E2%80%90-Final-%E2%80%90-Group-4)  

---

# Features To Be Tested  

## **List of Functional Requirements**  

| Feature | Requirement IDs |
|---------|----------------|
| **User Signup, Login, and Admin Login** | FR 1.1, FR 1.2, FR 1.3, FR 1.4, FR 1.5, FR 1.6 |
| **Adding, Editing, and Deleting Products by Admin** | FR 2.1, FR 2.2, FR 2.3 |
| **Browsing Products** | FR 3.1, FR 3.2 |
| **Adding Products to Wishlist** | FR 4.1, FR 4.2 |
| **Placing an Order** | FR 5.1, FR 5.2 |
| **Tracking an Order** | FR 6.1 |
| **Updating Order Status** | FR 7.1 |

---

## Not to Be Tested  

| Feature | Requirement ID | Rationale |
|---------|---------------|-----------|
| **Leave a Review and Rating** | N/A | The system can allow ratings and reviews for purchased products, but they cannot be verified. |
| **Live GPS Tracking Implementation** | FR 6.2 | UI can verify tracking updates, but actual GPS functionality cannot be tested. |

---

## Approach  

### **Tools Used for UI Testing**  

- **Selenium Framework/Tool** – Automates browser testing for front-end validation.  
- **Selenium WebDriver** – Simulates user interactions with the grocery website.  
- **Selenium WebDriver (Chrome)** – Executes UI tests specifically on the Chrome browser.  
- **ChromeDriver** – Ensures seamless execution of Selenium tests in the Chrome environment.  

### **Methods**  

- **UI Testing:**  
  - Perform automated UI testing to ensure proper functionality of navigation, forms, and interactive elements.  
  - Validate that product browsing, order placement, and user authentication work correctly across different devices and screen sizes.  

---

## **Test Deliverables**  

For each functional requirement, the following will be created:  

- **Test Cases**  
  - **General cases:** Validate typical user actions like browsing products, placing orders, and making payments.  
  - **Error cases:** Test handling of invalid inputs, such as incorrect login credentials or incomplete order details.  
  - **Edge cases:** Check system behavior with large product catalogs, high order volumes, and maximum payment amounts.  

### **How It Will Be Tested**  

- **Automating Browser Testing:** Selenium framework will validate front-end interactions.  
- **Simulating User Actions:** Selenium WebDriver will mimic real user interactions on the website.  
- **Chrome-Specific Testing:** Selenium WebDriver (Chrome) will be used to execute tests in the Chrome browser.  
- **Test Execution:** ChromeDriver will run the Selenium tests in a controlled Chrome environment.  

### **Pass/Fail Criteria**  

- A UI test **passes** if the interface elements function correctly, display properly, and respond as expected to user interactions, including valid and invalid inputs.  

---

## **Test Cases**  

### **1. User Signup, Login, and Admin Login**  

| Requirement | Test Case Description | Test Type | Tester | Completed |Test Case sheet|
|------------|----------------------|----------|--------|-----------|------------|
| FR 1.1 | Test the Register functionality with valid user data | UI | Akanksha & Bhargav | Yes |[Test Case F.R.1.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.1.xlsx)|
| FR 1.2 | Test the login functionality with valid admin data | UI | Akanksha & Praneeth | Yes |[Test Case F.R.1.2](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.2.xlsx)|
| FR 1.3 | Test the login functionality with valid user details | UI | Akanksha & Varsha | Yes |[Test Case F.R.1.3](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.3.xlsx)|
| FR 1.4 | Test the Register functionality with invalid user data | UI | Akanksha & Padma | Yes |[Test Case F.R.1.4](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.4.xlsx)|
| FR 1.5 | Test the Login functionality with incorrect credentials of user | UI | Akanksha & Manichandra | Yes |[Test Case F.R.1.5](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.5.xlsx)|
| FR 1.6 | Test the Login functionality with incorrect credentials of admin | UI | Akanksha & Bhargav | Yes |[Test Case F.R.1.6](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.6.xlsx)|

---

### **2. Adding, Editing, and Deleting Products by Admin**  

| Requirement | Test Case Description | Test Type | Tester | Completed |Test Case Sheet|
|------------|----------------------|----------|--------|-----------|---------|
| FR 2.1 | Adding products into the store by Admin | UI | Akanksha & Praneeth | No |[Test Case F.R.2.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%202.1.xlsx)|
| FR 2.2 | Editing products in the store by Admin | UI | Akanksha & Varsha | No |[Test Case F.R.2.2](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%202.2.xlsx)|
| FR 2.3 | Deleting products in the store by Admin | UI | Akanksha & Padma | Yes |[Test Case F.R.2.3](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%202.3.xlsx)|

---

### **3. Browsing Products by Category**  

| Requirement | Test Case Description | Test Type | Tester | Completed |Test Case Sheet|
|------------|----------------------|----------|--------|-----------|-------|
| FR 3.1 | Browsing products by category in the stores. | UI | Akanksha & Manichandra | Yes |[Test Case Sheet F.R.3.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%203.1.xlsx)|
| FR 3.2 | Retrieving products by category and adding selected items to cart. | UI | Akanksha & Bhargav | Yes |[Test Case Sheet F.R.3.2](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%203.2.xlsx)|

---

### **4. Adding products to user wishlist** 
| Requirement | Test Case Description                         | Test Type | Person Responsible   | Completed | Test Case Sheet |
|-------------|-----------------------------------------------|-----------|----------------------|-----------|-----------------|
| FR 4.1      | Adding products to wishlist in User dashboard | UI        | Akanksha & Praneeth   | Yes       |[Test Case F.R.4.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%204.1.xlsx)|
| FR 4.2      | Removing product from wishlist                | UI        | Akanksha & Varsha     | Yes       |[Test Case F.R.4.2](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%204.2.xlsx)|                 |

---

### **5. Placing an order**
| Requirement | Test Case Description                           | Test Type | Person Responsible    | Completed | Test Case Sheet |
|-------------|-------------------------------------------------|-----------|-----------------------|-----------|-----------------|
| FR 5.1      | Shopping Cart Review and Checkout Process      | UI        | Akanksha & Padma      | Yes       | [Test Case F.R.5.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%205.1.xlsx) |
| FR 5.2      | Order Confirmation and Delivery Details Selection | UI        | Akanksha & Manichandra | Yes       |[Test Case F.R.5.2](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%205.2.xlsx) |

---

### **6. Track an Order**  

| Requirement | Test Case Description | Test Type | Tester | Completed |Test Case Sheet|
|------------|----------------------|----------|--------|-----------|------|
| FR 6.1 | Tracking an order placed by the user | UI | Akanksha & Bhargav | Yes |[Test Case Sheet F.R.6.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%206.1.xlsx)|

---
## **7. Updating Order Status**

| Requirement | Test Case Description | Test Type | Tester | Completed |Test Case Sheet|
|------------|----------------------|----------|--------|-----------|-------|
| FR 7.1 | Updating order status for the user | UI | Akanksha & Praneeth | Yes |[Test Case Sheet F.R.7.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%207.1.xlsx)|

---

