# **Requirements for Deploying Maryville Mart Backend**

To deploy the Maryville Mart backend successfully, ensure the following are in place:

• **Hosting Solution:** Vercel is selected for its serverless capabilities, automatic scaling, and developer-friendly deployment process.  
• **Node.js Environment:** The application relies on Node.js with Express.js, requiring a compatible runtime environment.  
• **Datastore:** MySQL stores user profiles, product inventory, and order history, necessitating a live database instance.  
• **Image Storage:** Cloudinary is used to store and serve product images (e.g., groceries, banners) for fast loading and scalability.  
• **Email Notifications:** Google SMTP is integrated to send order confirmations, account updates, and promotional emails.  
• **Configuration Security:** Sensitive credentials (e.g., database details, API keys) are managed via environment variables for protection.  
• **Source Control:** GitHub is employed to manage the codebase and facilitate deployment.  

_________________________

## **Deployment Steps on Vercel**

### **Step 1: Set Up Vercel Account**

1. Create a Vercel Account:  
• Go to [vercel.com](https://vercel.com/) and sign up using a GitHub account for easy repository access.

2. Access the Dashboard:  
• Log in to Vercel and navigate to the main dashboard to start the deployment process.

### **Step 2: Connect GitHub Repository**

1. Link GitHub:  
• In the Vercel dashboard, click Import Project and authorize Vercel to access GitHub repositories.  

2. Select Maryville Mart Repository:  
• Choose the maryville-mart repository containing the backend code.  

### **Step 3: Configure the Project**

1. Import the Project:  
• After selecting the repository, Vercel will detect it as a Node.js project. Click Continue to proceed.

2. Set Project Settings:  
• Framework Preset: Select Node.js as the preset.  
• Root Directory: `/src ` 
• Build Command: `npm install` to install dependencies.  
• Start Command: `npm run app`

### **Step 4: Define Environment Variables**

1. Navigate to Environment Variables:  
• In the project settings on Vercel, go to the Environment Variables section.

2. Add Necessary Variables:  
• Input the following key-value pairs:
```
PORT=3000
DB_HOST=<host>
DB_USER=<username>
DB_PASSWORD=<password>
DB_NAME=maryville_mart_db
GOOGLE_SMTP_USER=<email id>
GOOGLE_SMTP_PASS=<password>
CLOUDINARY_CLOUD_NAME=<cloud_name>
CLOUDINARY_API_KEY=<api_key>
CLOUDINARY_API_SECRET=<api_secret>
```

### **Step 5: Deploy the Application**

1. Initiate Deployment:  
• Click Deploy in the Vercel dashboard to start the process.

2. Track Deployment Status:  
• Monitor the build logs in real-time on Vercel to confirm that dependencies are installed and the app is deployed successfully.

### **Step 6: Access and Customize the Domain**

1. Get the Vercel URL:  
• After deployment, Vercel provides a URL (e.g., `https://maryville-mart.vercel.app`). Use this to access the backend.

2. Add a Custom Domain (Optional):  
• In the Domains tab, add a custom domain (e.g.,` www.maryvillemart.com`) and configure DNS settings as prompted by Vercel.

### **Step 7: Verify and Maintain the Deployment**

1. Test the Live Application:  
• Open the deployed URL and test key functionalities (e.g., fetching products, placing orders).

2. Monitor Logs:  
• Use Vercel’s Logs tab to view runtime logs and debug any issues.

3. Update the App:  
• Push changes to the GitHub repository, and Vercel will automatically redeploy the updated code.

______________________________________________
## **Testing the Deployment**

### **Validate Backend Operations**

• **Objective:** Ensure the backend is fully operational after deployment.  
• ** Actions:** Test all API endpoints (e.g., `/api/products`, `/api/orders`) using tools like Postman or curl. Confirm that responses are correct and database interactions (e.g., retrieving product lists, saving orders) work as intended.

### **Confirm Database Connectivity**

• **Objective:** Verify the application’s connection to the production MySQL database.  
• **Actions:** Check that the app can connect to the MySQL instance using the configured credentials. Perform Create, Read, Update, and Delete (CRUD) operations—e.g., add a test product, retrieve it, update its price, and delete it—to ensure data persistence.

### **Test Authentication and Authorization**

• **Objective:** Ensure security mechanisms protect user access and actions.  
• **Actions:** Validate that user login works only with correct credentials. Test role-based access (users, admins) by attempting restricted operations (e.g., updating inventory as a customer) and confirming they are blocked for unauthorized users.

### **Verify User Interface Functionality**

• **Objective:** Confirm the frontend (if deployed) interacts correctly with the backend.  
• **Actions:** Load the web application in a browser, navigate through pages (e.g., product catalog, cart), and perform actions like adding items to the cart. Check for errors, responsiveness, and data consistency between the UI and backend.