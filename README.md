Todo Management REST API

A backend application developed using Java, Spring Boot, Spring Data JPA, and MySQL to manage daily tasks through RESTful APIs.

Project Overview

The Todo Management REST API allows users to create, view, update, and delete tasks. It stores task information in a MySQL database.

Technologies Used

- Java 21
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- Maven
- Postman

Features

- Create a new task
- Retrieve all tasks
- Retrieve a task by ID
- Update existing tasks
- Delete tasks
- Filter tasks by status
- Validate task title and description

Task Details

Each task contains:

- ID
- Title
- Description
- Status (TODO, IN_PROGRESS, DONE)
- Due Date

API Endpoints

Method| Endpoint| Description
POST| "/api/tasks"| Create a task
GET| "/api/tasks"| Get all tasks
GET| "/api/tasks/{id}"| Get task by ID
PUT| "/api/tasks/{id}"| Update a task
DELETE| "/api/tasks/{id}"| Delete a task

Database

Database: "todo_db"

Table: "tasks"

The application uses Spring Data JPA and Hibernate to interact with MySQL.

How to Run the Project

1. Clone the repository.
2. Open the project in your IDE.
3. Configure your MySQL database credentials in "application.properties".
4. Run the Spring Boot application.
5. Test the API endpoints using Postman.

Learning Outcomes

- Developed RESTful APIs using Spring Boot.
- Connected a Java application to MySQL.
- Implemented CRUD operations using Spring Data JPA.
- Tested API endpoints using Postman.

Author

V.Harini

Project: Todo Management REST API