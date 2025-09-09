🍴 Food Website

A Spring Boot web application for managing food items and users. The project includes user authentication, admin dashboard, and CRUD operations for food items.

📂 Project Structure
FoodWebsite/
 ├── src/
 │   ├── main/
 │   │   ├── java/com/example/FoodWebsite/
 │   │   │   ├── controller/      # Web Controllers  
 │   │   │   ├── model/           # Data Models (Admin, User, FoodItem)  
 │   │   │   ├── repository/      # Repositories (JPA interfaces)  
 │   │   │   └── FoodWebsiteApplication.java  # Main Spring Boot App  
 │   │   └── resources/
 │   │       ├── templates/       # Thymeleaf HTML templates  
 │   │       └── application.properties  # App Configuration  
 ├── pom.xml                      # Maven Dependencies  
 └── README.md                    # Project Documentation

🚀 Features

✅ User Registration & Login

✅ Admin Dashboard

✅ Manage Food Items (Add, Edit, Delete)

✅ Manage Users

✅ My Account page

✅ Secure Authentication

🛠️ Tech Stack

Backend: Spring Boot (Java)

Frontend: Thymeleaf, HTML, CSS

Database: (You can specify MySQL / H2 depending on config)

Build Tool: Maven

⚙️ Installation & Setup

Clone the repository

git clone https://github.com/yourusername/FoodWebsite.git
cd FoodWebsite


Build the project using Maven

mvn clean install


Run the application

mvn spring-boot:run


Access in browser

http://localhost:8080
