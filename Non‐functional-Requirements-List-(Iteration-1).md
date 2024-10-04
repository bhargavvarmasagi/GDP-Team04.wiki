# Non-Functional Requirements for Maryville Grocery Delivery Management System

## 1. Performance

### 1.1 Order Processing Speed
- The system should process and confirm customer orders within **3 seconds** to avoid manual entry delays.

### 1.2 Real-Time Updates
- The system should provide delivery status updates to both customers and management within **1 second** of receiving new information (e.g., order placement, out for delivery).

---

## 2. Security

### 2.1 Data Encryption
- All customer and order information, including payment details, must be encrypted using **AES-256** encryption during transmission and at rest.

### 2.2 Authentication
- The system must implement **role-based access controls** to ensure that only authorized users can access specific parts of the system (e.g., delivery staff, admin, customers).

---

## 3. Availability

### 3.1 Uptime
- The system should maintain **99.9% uptime** to ensure it remains operational, particularly during peak ordering times.

### 3.2 Redundancy
- Ensure critical components such as order processing and delivery tracking have **redundancy**, so the system remains functional even if a component fails.
