Project Overview

This is my first project — a simple E-Commerce Backend built with Spring Boot.
It provides REST APIs for managing products with details like name, description, price, and category.
The backend uses H2 Database for easy setup and testing.

✨ Features

--> ➕ Add new products

--> 📂 View all products

--> 🔍 Search products by name/description

--> 📝 Update product details

--> ❌ Delete products

--> 🛠️ Tech Stack

Backend: Spring Boot

Database: H2 (in-memory)

Build Tool: Maven

📂 Project Setup
# Clone the repository
git clone https://github.com/your-username/ecommerce-backend.git

# Run the project
mvn spring-boot:run

⚙️ H2 Database Configuration

The H2 console is enabled for testing:

URL: http://localhost:8080/h2-console

JDBC URL: jdbc:h2:mem:ecommerce

Username: sa

Password: (leave empty unless set in application.properties).
