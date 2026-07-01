#  Food Ordering System

A simple Food Ordering System developed using Java Servlets, JSP, JDBC, MySQL, HTML, and CSS. The project allows customers to register, log in, browse food items, and place orders, while the administrator can manage the food menu.

---

##  Features

### Customer
- Customer Registration
- Customer Login
- View Food Menu
- Place Food Order
- View My Orders
- Logout

### Admin
- Admin Login
- Add Food Item
- View Food Items
- Update Food Item
- Delete Food Item
- Logout

---

##  Technologies Used

- Java
- JSP
- Servlets
- JDBC
- MySQL
- HTML5
- CSS3
- Apache Tomcat
- Eclipse IDE

---

##  Project Structure

```
FoodOrderingSystem/
│
├── src/
│   ├── controller/
│   ├── DAO/
│   ├── model/
│   └── util/
│
├── WebContent/
│   ├── css/
│   ├── *.jsp
│   ├── *.html
│   └── WEB-INF/
│
└── README.md
```

---

##  Database Tables

- Admin
- Customer
- Food
- Orders
- Order_Items

---

##  Setup Instructions

### 1. Clone Repository

```bash
git clone git@github.com:chaitanya-hase/FoodOrderingSystem.git
```

### 2. Import Project

- Open Eclipse
- Import Existing Project
- Configure Apache Tomcat

### 3. Create Database

Create a MySQL database.

```sql
CREATE DATABASE FoodOrderSystem;
```

Import all required tables.

### 4. Configure Database Connection

Update `DBConnection.java`

```java
String url = "jdbc:mysql://localhost:3306/FoodOrderSystem";
String user = "root";
String password = "your_password";
```

### 5. Run Project

Start Tomcat Server and open:

```
http://localhost:8080/FoodOrderingSystem/
```

---

##  Modules

### Customer Module

- Register
- Login
- View Menu
- Place Order
- View Orders

### Admin Module

- Login
- Add Food
- Update Food
- Delete Food
- View Food List

---

##  Screenshots

You can add screenshots here.

- Home Page
- Customer Login
- Admin Dashboard
- Food Menu
- Order Page

---

##  Future Enhancements

- Shopping Cart
- Online Payment
- Order Tracking
- Search Food
- Food Images
- Responsive UI
- Password Encryption
- Admin Dashboard Analytics

---

##  Author

**Chaitanya Hase**

GitHub: https://github.com/chaitanya-hase

---

## ⭐ If you like this project

Give this repository a ⭐ on GitHub.
