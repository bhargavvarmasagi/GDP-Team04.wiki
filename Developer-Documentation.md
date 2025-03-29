# **Maryville Mart - Developer Documentation**

 ## **Project Overview**

Maryville Mart is an e-commerce web platform that allows users to browse, purchase, and manage products online. The system supports secure authentication, product management, and order processing, ensuring a seamless shopping experience. The backend handles business logic, database management, and email notifications, while the frontend provides a dynamic user interface for customer interactions.
______________________________________

 ## **Technologies Used**

### **Backend**

• **MySQL -** Manages relational database storage for users, products, and orders.  
• **Google SMTP -** Sends transactional emails such as order confirmations and user verification.  
• **Cloudinary -** Stores product images securely in the cloud.  
• **Node.js with Express.js -** Implements server-side logic, API endpoints, and routing.  

### **Frontend**

•	**HTML, CSS, JavaScript -** Powers the responsive and user-friendly interface.

### **Testing**

•	**Selenium-web-driver:** Facilitates to write ui test cases to run tests in chrome browser.  
•	**Selenium tool:** Facilitates to to run test cases in chrome browser.

### **Development Tools**

•	**GitHub -** Used for version control and team collaboration, helping track code changes, manage pull requests, and resolve conflicts efficiently.    
•	**Postman -** Used to test and debug APIs, ensuring endpoints functioned correctly by simulating requests and inspecting responses.   
•	**Visual Studio Code -** The primary IDE for development, providing features like syntax highlighting, debugging, and seamless integration with GitHub for easy code management.
________________________________________

## **Configuration Guide**

### **1. MySQL Database Setup**

1. **Install MySQL** from the [MySQL Official Site](https://www.mysql.com/).  
2. **Create a new database:**  

```
CREATE DATABASE maryville_mart;
USE maryville_mart;  
```
3. Define tables (Users, Products, Orders, etc.) as per schema.


### 2. **Google SMTP Setup**

1.  Enable App Passwords:  
       • Navigate to [Google Account Security](https://myaccount.google.com/security).  
       • Enable 2-Step Verification if not already done.  
       • Generate an App Password for email authentication.  

### 3. **Cloudinary Setup**

1. Sign up at [Cloudinary](https://cloudinary.com/).
2. Retrieve API credentials from the dashboard:  
       • Cloud Name  
       • API Key  
       • API Secret  
3. Edit the Cloudinary Env variables in .env file  

  

### **4. GitHub Repository Setup**   

1. Create a repository named maryville-mart on GitHub.
2. Clone the repository:

 ```
git clone <https://github.com/bhargavvarmasagi/GDP-Team04.git>
```
________________________________________

## **Project Setup**

### **1. Backend Installation**

1. Install Node.js from [Node.js Official Site](https://nodejs.org/).  
2. Set up the backend project:  

```
mkdir maryville-mart-backend && cd maryville-mart-backend
npm init -y
```  
3. Install required dependencies:  

```
npm install express mysql nodemailer cloudinary dotenv selenium-web-driver  
``` 

### **2. Environment Variables Configuration**

Create a .env file in the root directory and add:
```
     PORT=3000
     DB_HOST= host
     DB_USER= username
     DB_PASSWORD=password
     DB_NAME=maryville_mart_db
     GOOGLE_SMTP_USER=email id
     GOOGLE_SMTP_PASS= password
     CLOUDINARY_CLOUD_NAME=cloud_name
     CLOUDINARY_API_KEY= api_key
     CLOUDINARY_API_SECRET= api_secret 
```

### **3. Database Initialization**

Run the SQL schema setup in MySQL to create necessary tables (Users, Products, Orders, etc.).

### **4. Running the Backend Server**

1. Navigate to the backend directory:  

```	
cd maryville-mart-backend 
```

2. Install dependencies:

```
npm install
```

3. Start the server:

```
npm run start 
```  

 • Server runs on http://localhost:4000

### **5. Testing with Selenium-web-driver** 

Run tests using:  
```
npm run test:ui 
```
________________________________________

## **Development Workflow** 

### **1. Cloning the Repository**
```
git clone <repository_url>
```

### **2. Branching Strategy**

Create feature branches for development:  
``` 
git checkout -b feature/<feature-name>
```

### **3. Committing Changes**

1. Stage changes:  

```
git add .
```

2. Commit changes:
  
```
git commit -m "Commit message" 
```

3. Push to GitHub:
  
```
git push origin <branch>
``` 

### **4. Code Review & Merge Process**

• Submit a Pull Request (PR) for code review.  
• Upon approval, merge into the main branch.
________________________________________

## **API Endpoints (For Postman)**

### **User Authentication**

• Register User  
`POST /api/auth /register `  

• Login User  
 `(POST /api/auth/login)`

### **Product Management**

• Get All Products  
` (GET /api/public/getProducts)`  

• Add New Product  
 `(POST /api/admin/products)`  

• Update Product  
` (PUT /api/admin /products/:id)`  

• Delete Product  
` (DELETE /api/admin /products/:id)`  

### **Order Processing**

• Create Order  
`(POST /api/public /order)` 
 
• Fetch Orders   
`(GET /api/public /orders)`
________________________________________

## **Conclusion**

This documentation serves as a technical guide for setting up and developing the Maryville Mart e-commerce platform. It covers configuration, development workflow, API reference, and testing strategies, ensuring smooth project execution for developers. Happy coding!
________________________________________