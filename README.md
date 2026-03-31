# 🛒 Online Shopping System (C++ OOP + File Handling)

## 📌 Project Overview
This is a console-based **Online Shopping System** developed in C++ using **Object-Oriented Programming (OOP)** concepts and **File Handling**.  

The system allows:
- Admin to add and manage products  
- Customers to browse products, add items to cart, and generate bills  

All product data is stored permanently using file handling.

---

## 🚀 Features

### 👨‍💼 Admin
- Add new products  
- View all products  

### 🛍️ Customer
- View available products  
- Add products to cart  
- View cart items  
- Generate total bill  

---

## 🧠 OOP Concepts Used

| Concept        | Implementation |
|---------------|--------------|
| Encapsulation | Product class with private data |
| Abstraction   | User abstract class |
| Inheritance   | Admin & Customer classes |
| Polymorphism  | Virtual `menu()` function |

---

## 💾 File Handling

- Product data is stored in: `products.txt`
- Data is:
  - Saved automatically when a product is added
  - Loaded automatically when program starts

### 📂 Example File Format
