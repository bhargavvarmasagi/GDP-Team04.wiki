## Arrangement of Functional Requirements into Corresponding Features :
- User Signup, Login, and Admin Login
- Adding, Editing, and Deleting Products by Admin
- Browsing Products by category
- Adding Products to Wishlist
- Placing an Order
- Tracking an Order
- Updating Order Status
## Completed (Completely tested and working)
| Requirement | Test Case Description                                          | Test Type             | Test Case Sheet       |
|-------------|----------------------------------------------------------------|------------------------|------------------------|
| FR 1.1      | Test the Register functionality with valid user data          | Automated UI Testing   | [Test Case F.R.1.1](https://github.com/bhargavvarmasagi/GDP-Team04/blob/main/Test%20Plans/Test%20Case%20F.R%201.1.xlsx)      |
| FR 1.2      | Test the login functionality with valid admin data            | Automated UI Testing   | Test Case F.R.1.2      |
| FR 1.3      | Test the login functionality with valid user details          | Automated UI Testing   | Test Case F.R.1.3      |
| FR 1.4      | Test the Register functionality with invalid user data        | Automated UI Testing   | Test Case F.R.1.4      |
| FR 1.5      | Test the Login functionality with incorrect user credentials  | Automated UI Testing   | Test Case F.R.1.5      |
| FR 1.6      | Test the Login functionality with incorrect admin credentials | Automated UI Testing   | Test Case F.R.1.6      |
| FR 2.1      | Adding products into the store by Admin                       | Automated UI Testing   | Test Case F.R.2.1      |
| FR 2.2      | Editing products in the store by Admin                        | Automated UI Testing   | Test Case F.R.2.2      |
| FR 2.3      | Deleting products in the store by Admin                       | Automated UI Testing   | Test Case F.R.2.3      |
| FR 3.1      | Browsing products by category in the stores                   | Automated UI Testing   | Test Case F.R.3.1      |
| FR 4.1      | Adding products to wishlist in User dashboard                 | Automated UI Testing   | Test Case F.R.4.1      |
| FR 4.2      | Removing product from wishlist                                | Automated UI Testing   | Test Case F.R.4.2      |
| FR 5.1      | Shopping Cart Review and Checkout Process                     | Automated UI Testing   | Test Case F.R.5.1      |
| FR 7.1      | Updating order status to the user                             | Automated UI Testing   | Test Case F.R.7.1      |
## Completed (Has tests but need more tests or fixes) 
| Requirement | Test Case Description                                              | Test Type             | Test Case Sheet       |
|-------------|--------------------------------------------------------------------|------------------------|------------------------|
| FR 3.2      | Retrieving products by category and adding selected items to cart | Automated UI Testing   | Test Case F.R.3.2      |
| FR 5.2      | Order Confirmation and Delivery Details Selection                 | Automated UI Testing   | Test Case F.R.5.2      |
| FR 6.1      | Tracking page for orders placed by the user                       | Automated UI Testing   | Test Case F.R.6.1      |
## Completed (Untestable)
- Verify that the system uses a relational database to store information about items, orders, and clients.
- UI can verify tracking updates, but actual GPS functionality cannot be tested.
## Completed (Untested)
- Verifying that the users can rate and review products and stores.
- Testing whether system sends alerts to users regarding their order status (ex: confirmed, shipped)
- Sending shipment instructions to the delivery staff when an order is ready for pickup.
## Uncompleted
- Location-based services to provide appropriate delivery time forecasts depending on the user's present location.
