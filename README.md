Ticket Support Application

A web-based Helpdesk / Ticket Support System built with Spring Boot, Spring Security, Thymeleaf, and MySQL.
The application allows users to create, view, edit, and manage support tickets in a secure and structured way.

🚀 Features

🔐 User authentication with Spring Security

📝 Create support tickets

📋 View all tickets

🔍 View ticket details

✏️ Edit ticket information

🔄 Update ticket status

❌ Error handling with custom error pages

🎨 Custom login page with modern UI

🗄️ Persistent data storage using MySQL

🧩 MVC architecture (Controller, Service/Repository, View)
🛠️ Technologies Used
Backend

Java 17+

Spring Boot

Spring MVC

Spring Security

Spring Data JPA

Hibernate

Frontend

Thymeleaf

HTML5

CSS3

Database

MySQL

Tools

IntelliJ IDEA

Maven

Git
📂 Project Structure
src/main/java/com/example/ticket
│
├── controller
│   ├── TicketController.java
│   ├── TestController.java
│   └── AuthController.java
│
├── model
│   ├── Ticket.java
│   └── User.java
│
├── repository
│   ├── TicketRepository.java
│   └── UserRepository.java
│
└── config
    └── SecurityConfig.java

src/main/resources
│
├── templates
│   ├── login.html
│   ├── create-ticket.html
│   ├── tickets.html
│   ├── ticketDetails.html
│   ├── editTicket.html
│   └── error.html
│
└── application.properties
🔐 Authentication & Security

Login is handled via Spring Security

Custom login page: /login

After login, users are redirected to:

/create-ticket


Unauthorized users are redirected to the login page

Passwords should be stored encrypted (BCrypt recommended)

🌐 Application URLs
URL	Description
/login	Login page
/create-ticket	Create a new ticket
/tickets	View all tickets
/ticket/{id}	View ticket details
/ticket/{id}/edit	Edit a ticket
🗄️ Database Configuration (MySQL)

The application connects to MySQL using Spring Data JPA.

application.properties
spring.datasource.url=jdbc:mysql://localhost:3306/ticket_app
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect

spring.thymeleaf.cache=false
🧪 Controllers Overview
TicketController

Handles:

Creating tickets

Listing tickets

Viewing ticket details

Editing tickets

Updating ticket status

TestController

Used for:

Initial routing

Testing views

Avoids putting logic directly in the main controller

AuthController

Handles:

Custom login page mapping

▶️ How to Run the Application

Clone the repository:

git clone https://github.com/your-username/ticket-support-app.git


Open the project in IntelliJ IDEA

Configure MySQL credentials in application.properties

Run the application:

mvn spring-boot:run


Open your browser:

http://localhost:8080/login

📌 Future Improvements

User roles (ADMIN / USER)

Ticket assignment to users

Pagination & filtering

File attachments

Email notifications

REST API support

Better UI styling with Bootstrap or Tailwind

👤 Author

Developed by Alexandra Grosu 
Java Backend Developer
Spring Boot | MySQL | Security | MVC
