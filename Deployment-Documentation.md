# Requirements for Deploying Maryville Mart Backend

To deploy the Maryville Mart backend successfully, ensure the following are in place:

## Node.js Environment  
The application relies on Node.js with Express.js, requiring a compatible runtime environment.

## Datastore  
MySQL stores user profiles, product inventory, and order history, necessitating a live database instance.

## Image Storage  
Cloudinary is used to store and serve product images (e.g., groceries, banners) for fast loading and scalability.

## Email Notifications  
Google SMTP is integrated to send order confirmations, account updates, and promotional emails.

## Configuration Security  
Sensitive credentials (e.g., database details, API keys) are managed via environment variables for protection.

## Source Control  
GitHub is employed to manage the codebase and facilitate deployment.

## Hosting Solution  
Vercel is selected for its serverless capabilities, automatic scaling, and developer-friendly deployment process.
