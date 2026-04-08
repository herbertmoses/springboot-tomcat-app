# Spring Boot Tomcat Web Application

A simple Spring Boot web application demonstrating:

* Spring Boot MVC
* JSP views
* Form submission
* Validation
* Embedded Tomcat server

---

# Tech Stack

* Java 21
* Spring Boot
* Maven
* Embedded Tomcat
* JSP / JSTL

---

# Prerequisites

Install:

* Java 21
* Maven

Verify:

```
java -version
mvn -version
```

---

# Run Application

Run using Maven:

```
mvn spring-boot:run
```

Or run the main class:

```
SpringbootAppApplication.java
```

---

# Access Application

Open browser:

```
http://localhost:8080/form
```

---

# Example Flow

1. Open form page
2. Enter name and email
3. Submit form
4. Application displays welcome message

---

# Project Structure

```
src/main/java/com/example
    SpringbootAppApplication.java
    HelloController.java
    User.java

src/main/resources
    application.properties

src/main/webapp/WEB-INF/views
    form.jsp
    result.jsp
```

---

# Key Features

Spring Boot automatically provides:

* Embedded Tomcat
* DispatcherServlet
* Component scanning
* MVC configuration

No `web.xml` or manual Tomcat deployment required.

---

# Build Application

```
mvn clean package
```

This generates:

```
target/springboot-app.jar
```

Run the JAR:

```
java -jar target/springboot-app.jar
```

---

# Future Improvements

* REST APIs
* Database integration
* Docker containerization
* Microservices architecture
