# E-Commerce Web Application

A full-stack e-commerce web application built with Java and Spring Boot. Customers can browse products, add them to a cart and place orders. Admins can manage products and view all orders.

## Features

**User**
- Register and log in
- Browse products on the dashboard
- Add products to the cart and remove them
- Checkout and receive an order email
- View order history

**Admin**
- Admin dashboard
- Add, edit and delete products, with image upload
- View all customer orders

**Security**
- Role-based access control (Admin and User) with Spring Security
- Passwords hashed with BCrypt

## Tech Stack

- **Backend:** Java, Spring Boot, Spring Security, Spring Data JPA
- **Frontend:** Thymeleaf, HTML, CSS
- **Database:** MySQL
- **Email:** Spring Mail (Gmail SMTP)
- **Build tool:** Maven

## Getting Started

### Prerequisites
- JDK 24 or the version set in `pom.xml`
- MySQL running locally
- Maven (or use the included `mvnw`)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/Aadityasepta/e_commerce.git
   cd e_commerce/ecommerce
   ```
2. Create the database:
   ```sql
   CREATE DATABASE ecommerce_db;
   ```
3. Set these environment variables:
   ```
   DB_USERNAME=root
   DB_PASSWORD=your_mysql_password
   MAIL_USERNAME=your_email@gmail.com
   MAIL_PASSWORD=your_gmail_app_password
   ```
4. Run the app:
   ```bash
   ./mvnw spring-boot:run
   ```
5. Open http://localhost:8090

## Project Structure

```
src/main/java/com/example/ecommerce/
├── config/       Security configuration
├── controller/   Auth, User and Admin controllers
├── entity/       User, Product, Order, OrderItem
├── repository/   Spring Data JPA repositories
└── service/      Auth, Product and Email services
src/main/resources/
├── templates/    Thymeleaf pages
└── static/       Images
```

## Author
Aaditya Septa
