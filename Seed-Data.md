### Instructions for Loading Seed Data
Wiki Page Link: - <br>
1. Use the Database Management System (DBMS) Interface: Log into your database management system using a graphical user interface like MySQL Workbench or a command-line interface like MySQL Command Line Client.<br>

2. Create a New Database: If you haven’t already created a database for the Maryville Grocery Delivery App, you can create it with the following command:<br>
`CREATE DATABASE maryville_grocery_delivery;`

3. Switch to the Database: Select the new database so that all subsequent commands are executed within it.
`USE maryville_grocery_delivery;`

4. Run the SQL Queries: Copy each SQL statement provided and paste it into your database management tool (e.g., MySQL Workbench, phpMyAdmin, or your SQL console). This will allow you to create the necessary tables and insert sample data into each one.
```
(3, 'PayPal', 1.99, '2023-03-03', 3, 3),
(4, 'Credit Card', 2.50, '2023-03-04', 4, 4),
(5, 'Credit Card', 3.49, '2023-03-05', 5, 5),
(6, 'Debit Card', 1.20, '2023-03-06', 6, 6),
(7, 'PayPal', 1.75, '2023-03-07', 7, 7),
(8, 'Credit Card', 1.80, '2023-03-08', 8, 8),
(9, 'Debit Card', 2.50, '2023-03-09', 9, 9),
(10, 'PayPal', 1.99, '2023-03-10', 10, 10);
```
5. Verify the Data: To confirm that data was successfully entered, run the following SELECT statements:-
```
SELECT * FROM Stores;
SELECT * FROM Products;
SELECT * FROM Customers;
SELECT * FROM Reviews;
SELECT * FROM Orders;
SELECT * FROM OrderItems;
SELECT * FROM Deliveries;
SELECT * FROM Payments;
```









