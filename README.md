# 🛒 Retail Purchase and Tracking System

## 📌 Project Overview
The Retail Purchase and Tracking System is a Java-based web application developed using Servlets, JSP, and MySQL.  
The system allows customers to request products, providers to respond with pricing, and administrators to manage products and monitor transactions.

This project demonstrates backend development, database connectivity, CRUD operations, file upload handling, and order tracking workflows.

---

## 🛠 Technologies Used

- Java (Servlets & JSP)
- JDBC
- MySQL
- Apache Tomcat
- HTML, CSS, Bootstrap
- JavaZoom File Upload Library
- SQLyog

---

## 🗄 Database Name
`rentalpurchase`

---

## 📂 Modules

### 👨‍💼 Admin Module
- Admin login
- Add new products
- Upload product images
- Manage product catalog

### 👤 Customer Module
- User registration & login
- View products
- Add to cart
- Place purchase requests

### 🏢 Provider Module
- View customer requests
- Reply with pricing
- View sales records
- Track orders

---

## 🧱 Database Tables

- user
- products
- categories
- cart
- reply
- purchase
- trackinfo
- provider1
- provider2
- provider3

---

## 🔌 JDBC Database Connection

```java
Class.forName("com.mysql.jdbc.Driver");
Connection con = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/rentalpurchase",
    "root",
    "root"
);
```

---

## 📦 Key Features

- Product image upload functionality
- CRUD operations using PreparedStatement
- Cart management system
- Multi-provider pricing response
- Order tracking system
- Role-based login (Admin / Customer / Provider)

---

## ▶️ How to Run the Project

1. Install MySQL.
2. Create database:
   ```sql
   CREATE DATABASE rentalpurchase;
   ```
3. Import the provided SQL file.
4. Add MySQL JDBC driver to your project libraries.
5. Configure Apache Tomcat server.
6. Deploy the project.
7. Run in browser:
   ```
   http://localhost:8080/YourProjectName
   ```

---

## 📁 Suggested Project Structure

```
Retail-Purchase-System/
│
├── src/
│   ├── databaseconnection/
│   │   └── databasecon.java
│   ├── AddProduct.java
│
├── WebContent/
│   ├── admin.jsp
│   ├── user.jsp
│   ├── provider1.jsp
│   ├── css/
│   ├── js/
│   ├── cartimages/
│
├── database/
│   └── rentalpurchase.sql
│
└── README.md
```

---

## 🎯 Learning Outcomes

- Implemented MVC-style Java Web Application
- Designed relational database schema
- Integrated file upload functionality
- Implemented order tracking workflow
- Applied JDBC for database operations

---

## 👩‍💻 Author
Gurleen Kaur  
Master of Engineering – Quality Systems Engineering  
Concordia University
