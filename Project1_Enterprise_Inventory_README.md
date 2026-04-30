# Enterprise Inventory Management System

A multi-module enterprise inventory management system built using **Java EE (JEE)** technology stack with JSP, Servlets, JDBC, and MySQL — directly aligned with IBM's Java/JEE application development requirements.

## 🛠️ Tech Stack
- **Backend:** Java EE, Servlets, JSP
- **Database:** MySQL, JDBC
- **Architecture:** MVC (Model-View-Controller)
- **Build Tool:** Maven
- **Server:** Apache Tomcat 9
- **Patterns:** DAO (Data Access Object), Dependency Injection, Transaction Management

## 📋 Features
- Product CRUD operations (Create, Read, Update, Delete)
- Transaction management with JDBC rollback support
- Role-based access (Admin / Staff)
- Inventory alerts for low stock
- Batch import of products via CSV
- Audit log for all inventory changes

## 📁 Project Structure
```
enterprise-inventory-jee/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── com/inventory/
│   │   │   │   ├── controller/       # Servlets (MVC Controllers)
│   │   │   │   │   ├── ProductServlet.java
│   │   │   │   │   ├── StockServlet.java
│   │   │   │   │   └── UserServlet.java
│   │   │   │   ├── model/            # Java Beans (POJOs)
│   │   │   │   │   ├── Product.java
│   │   │   │   │   ├── Stock.java
│   │   │   │   │   └── User.java
│   │   │   │   ├── dao/              # Data Access Layer
│   │   │   │   │   ├── ProductDAO.java
│   │   │   │   │   ├── StockDAO.java
│   │   │   │   │   └── DBConnection.java
│   │   │   │   └── service/          # Business Logic
│   │   │   │       ├── ProductService.java
│   │   │   │       └── TransactionService.java
│   │   ├── webapp/
│   │   │   ├── WEB-INF/web.xml
│   │   │   ├── index.jsp
│   │   │   ├── products.jsp
│   │   │   └── dashboard.jsp
├── pom.xml
└── README.md
```

## 💻 Core Code Samples

### DBConnection.java
```java
package com.inventory.dao;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnection {
    private static final String URL = "jdbc:mysql://localhost:3306/inventorydb";
    private static final String USER = "root";
    private static final String PASSWORD = "password";

    public static Connection getConnection() throws SQLException {
        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            return DriverManager.getConnection(URL, USER, PASSWORD);
        } catch (ClassNotFoundException e) {
            throw new SQLException("MySQL Driver not found", e);
        }
    }
}
```

### ProductDAO.java
```java
package com.inventory.dao;

import com.inventory.model.Product;
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class ProductDAO {

    public List<Product> getAllProducts() throws SQLException {
        List<Product> products = new ArrayList<>();
        String sql = "SELECT * FROM products";
        try (Connection conn = DBConnection.getConnection();
             Statement stmt = conn.createStatement();
             ResultSet rs = stmt.executeQuery(sql)) {
            while (rs.next()) {
                products.add(new Product(
                    rs.getInt("id"),
                    rs.getString("name"),
                    rs.getInt("quantity"),
                    rs.getDouble("price")
                ));
            }
        }
        return products;
    }

    public void addProduct(Product product) throws SQLException {
        String sql = "INSERT INTO products (name, quantity, price) VALUES (?, ?, ?)";
        try (Connection conn = DBConnection.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            conn.setAutoCommit(false); // Transaction Management
            try {
                ps.setString(1, product.getName());
                ps.setInt(2, product.getQuantity());
                ps.setDouble(3, product.getPrice());
                ps.executeUpdate();
                conn.commit();
            } catch (SQLException e) {
                conn.rollback(); // Rollback on failure
                throw e;
            }
        }
    }

    public void updateStock(int productId, int quantity) throws SQLException {
        String sql = "UPDATE products SET quantity = ? WHERE id = ?";
        try (Connection conn = DBConnection.getConnection();
             PreparedStatement ps = conn.prepareStatement(sql)) {
            conn.setAutoCommit(false);
            try {
                ps.setInt(1, quantity);
                ps.setInt(2, productId);
                ps.executeUpdate();
                conn.commit();
            } catch (SQLException e) {
                conn.rollback();
                throw e;
            }
        }
    }
}
```

### ProductServlet.java
```java
package com.inventory.controller;

import com.inventory.dao.ProductDAO;
import com.inventory.model.Product;
import javax.servlet.*;
import javax.servlet.http.*;
import java.io.IOException;
import java.util.List;

@WebServlet("/products")
public class ProductServlet extends HttpServlet {

    private ProductDAO productDAO = new ProductDAO();

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        try {
            List<Product> products = productDAO.getAllProducts();
            req.setAttribute("products", products);
            req.getRequestDispatcher("/products.jsp").forward(req, resp);
        } catch (Exception e) {
            throw new ServletException(e);
        }
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp)
            throws ServletException, IOException {
        String name = req.getParameter("name");
        int quantity = Integer.parseInt(req.getParameter("quantity"));
        double price = Double.parseDouble(req.getParameter("price"));
        Product product = new Product(0, name, quantity, price);
        try {
            productDAO.addProduct(product);
            resp.sendRedirect("products");
        } catch (Exception e) {
            throw new ServletException(e);
        }
    }
}
```

### MySQL Schema
```sql
CREATE DATABASE inventorydb;
USE inventorydb;

CREATE TABLE products (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    quantity INT NOT NULL DEFAULT 0,
    price DECIMAL(10,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE audit_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    product_id INT,
    action VARCHAR(50),
    changed_by VARCHAR(100),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

## 🚀 How to Run
1. Clone the repo: `git clone https://github.com/manapuramsaikrishna/enterprise-inventory-jee.git`
2. Import into IntelliJ IDEA or Eclipse as a Maven project
3. Configure MySQL and run the schema SQL above
4. Update `DBConnection.java` with your DB credentials
5. Deploy on Apache Tomcat 9
6. Visit: `http://localhost:8080/enterprise-inventory-jee/`

## 🎯 IBM JEE Concepts Demonstrated
- ✅ Java EE / JEE Technology Stack
- ✅ Transaction Management with JDBC rollback
- ✅ DAO Pattern (Data Access Framework)
- ✅ MVC Architecture using Servlets + JSP
- ✅ Enterprise Application Integration
- ✅ Maven Build & Dependency Management

---
**Author:** Manapuram Sai Krishna | B.Tech CSE, Raghu Engineering College (2025)
