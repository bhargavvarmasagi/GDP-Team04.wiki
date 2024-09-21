```
Maryville Grocery Delivery App Use Cases
Overview
The use cases for the Maryville Grocery Delivery App are outlined and explained on this page. The objectives, inputs, methods of interaction, and anticipated results of users are all outlined in these use cases for the app. Good communication flows and straightforward use case diagrams that represent the workflow are included with each use case.

Use Case 1: Browse Products by Category
Goal: The user wants to browse products in different categories.
Preconditions:
•	The user has opened the app and is on the homepage.
•	There is an inventory system connection between the app and the store.
Scenario:
1.	User chooses a store.
2.	User clicks on the "Browse by Category" option.
3.	System displays a list of product categories.
4.	User selects a category (e.g., Fruits).
5.	System retrieves and displays products from the selected category.
6.	User views the products with images, costs, and descriptions.
7.	User can add products to their cart.
Expected Output: A list of products in the chosen category, along with details such as cost and description.
Postconditions: The user can add the products they like to their cart.

Use Case 2: Search for a Product
Goal: The user wants to find a particular product by typing in a keyword.
Preconditions:
•	The user is logged in and on the app's homepage.
•	The app is connected to the store's inventory system.
Scenario:
1.	User types a product name or keyword (e.g., “drink") into the search bar.
2.	System searches the store’s inventory for matching products.
3.	System displays a list of products which match the search.
4.	User views the products with images, cost, and availability.
5.	User selects a product to view more information or add it to the cart.
Expected Output: A list of products that match what the user searched for.
Postconditions: User can view the item information or add it to their cart for purchase.

Use Case 3: Place an Order
Goal: The user wants to place a grocery order.
Preconditions:
•	The user has added items to the shopping cart.
•	The user is logged in and has a valid payment option saved or ready to use.
Scenario:
1.	User reviews the items in their cart to  make sure that everything is correct.
2.	User proceeds to checkout.
3.	System asks the user to select an address and payment method.
4.	User confirms the selected payment and delivery information.
5.	System processes the payment and finalizes the order.
6.	User receives a confirmation notification and estimated delivery time.
Expected Output: The user gets a confirmation that their order has been successfully placed, along with delivery information and an estimated arrival time.
Postconditions: The order is confirmed, and the user is informed about when to expect their groceries.

Use Case 4: Track an Order in Real-Time
Goal: The user wants to monitor their order status and receive live updates on its delivery progress.
Preconditions:
•	The user has already placed an order.
•	Delivery staff are using the tracking system to share live updates.
Scenario:
1.	User goes to the "My Orders" section of the app.
2.	User selects the specific order they want to track.
3.	The system shows the current order status.
4.	The system also provides real-time tracking, showing the delivery staff's present location.
5.	User can follow the map route and see updates as the driver approaches.
Expected Output: The app provides continuous updates on both the order’s status and the location of the delivery person.
Postconditions: The user is able to monitor the order until it reaches their place, tracking it live the entire way.

Use Case 5: Leave a Review
Goal: The user wants to provide feedback on a product.
Preconditions:
•	The user has successfully received their product.
Scenario:
1.	User goes to the "Order History" section.
2.	User selects a previous order from the list.
3.	System offers the option to leave a review or rate the product.
4.	User writes a review and give rating.
Expected Output: The review is submitted successfully and becomes visible to everyone.
Postconditions: The review is stored and displayed in the product review section for future customers to see.

Use Case 6: Manage Payment Methods
Goal: The user wants to manage their payment options by adding, updating, or removing them.
Preconditions:
•	The user is logged into their account.
Scenario:
1.	User accesses the "Payment Methods" section.
2.	User chooses the option to add a different payment method.
3.	System asks the user to provide their credit or debit card information.
4.	User gives the card details.
5.	System saves the new method to user’s account.
6.	User also has the option to edit or remove any past payment methods.
Expected Output: The payment method is successfully added, updated, or removed, with the information securely stored.
Postconditions: The updated payment method is saved and available for future transactions, while any methods that are deleted are no longer active.

Use Case 7: Update Delivery Address
Goal: The user wants to modify saved delivery addresses.
Preconditions:
•	The user is logged into their account.
Scenario:
1.	User goes to the "Account Settings" section.
2.	User chooses the "Manage Delivery Addresses" option.
3.	System shows a list of all saved addresses.
4.	User can add an address, modify an existing one, or delete an address.
5.	After making the changes, the user confirms the updates.
6.	Expected Output: The address is successfully added, edited, or removed.
Postconditions: The new address information is saved in the system and ready for use.

Use Case 8: Receive Order Notifications
Goal: The user wants to get notifications about the progress of order, including updates such as confirmation, preparation, and delivery.
Preconditions:
•	The user has placed an order and has notifications enabled.
•	The app is connected to a notification service.
Scenario:
1.	User places an order.
2.	After placing an order, the system sends a confirmation notification.

3.	As the order is being prepared, the user receives another notification related to preparation.

4.	When the delivery person is on the way, the system sends another notification.

5.	In the end, the system informs the user when the order has been delivered.
Expected Output: Messages are sent to the user at each stage of the order process.
Postconditions: The user gets live updates about their order status.
```