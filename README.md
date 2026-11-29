# First Spring Boot Application (MVC + Thymeleaf)

A simple Spring Boot web application (exercise 16, Task 1) with a controller
returning plain text and an HTML page rendered by Thymeleaf.

## How to run

Run `FirstProjectJavaSpringApplication` (or `mvnw spring-boot:run`).
The application starts on `http://localhost:8080`.

## Use cases

### 1. Plain text response
`GET /` returns text directly in the response body (`@ResponseBody`).

![Hello](screenshots/01-hello.png)

### 2. HTML page with default parameter
`GET /greeting` renders `greeting.html`. Without the `name` parameter it uses the default value `World`.

![Greeting default](screenshots/02-greeting-default.png)

### 3. HTML page with a request parameter
`GET /greeting?name=Vistula` passes `name` to the template through the `Model`.

![Greeting with name](screenshots/03-greeting-name.png)
