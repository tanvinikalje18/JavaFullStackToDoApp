# Java Full-Stack ToDo Application

## Description
A simple ToDo application built with **Java, Spring Boot, Thymeleaf, and H2 database**.  
Allows users to **add tasks**, **delete tasks**, and **view the task list in real-time**.

## Features
- Add new tasks with a title
- Delete tasks individually
- Tasks displayed dynamically on the webpage
- Responsive and clean UI using CSS

## Technologies
- Java 22
- Spring Boot 3.x
- Maven
- Thymeleaf
- HTML/CSS
- H2 in-memory database

## Project Structure
demo/
├─ src/main/java/com/example/demo/
│ ├─ DemoApplication.java
│ ├─ HomeController.java
│ ├─ Task.java
│ ├─ TaskController.java
│ └─ TaskRepository.java
├─ src/main/resources/templates/index.html
├─ src/main/resources/static/style.css
├─ src/main/resources/application.properties
└─ pom.xml

## How to Run
1. Open the project in **Eclipse**  
2. Right-click `DemoApplication.java` → **Run As → Java Application**  
3. Open browser → `http://localhost:8082/`  
4. Add or delete tasks and see updates in real-time
