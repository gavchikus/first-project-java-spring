# First Project Java Spring (Task 1)
## Description
This is a basic Spring Boot web application created as part of exercise 16.

The application handles incoming HTTP GET requests through a custom Spring controller.
## Technologies Used
* **Java**
* **Spring Boot**
* **Spring Web** 
* **Thymeleaf** 
* **Maven** 

## Screenshots (Application in Action)

### 1. Application Startup in IDE
![Application Startup](screenshots/console-startup.png)


### 2. Root Endpoint (`localhost:8080/`)
![Root Endpoint](screenshots/localhost-root.png)

### 3. Greeting View (`localhost:8080/greeting?name=Vistula`)
![Greeting Page](screenshots/localhost-greeting.png)

## How to Run
1. Clone or download the repository and open it in your IDE (e.g., IntelliJ IDEA)
2. Reload the Maven project to download all required dependencies
3. Run `FirstProjectJavaSpringApplication.java`
4. Open a web browser and navigate to `http://localhost:8080/` or `http://localhost:8080/greeting?name=Vistula`