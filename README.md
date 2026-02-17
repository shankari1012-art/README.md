# Customer–Order REST API (Spring Boot)

This project is a Spring Boot RESTful API developed for the Microservices Architecture assignment.

It demonstrates:
- One-to-many relationship (Customer → Orders)
- RESTful CRUD endpoints
- DTO usage (clean request/response models)
- Date handling using LocalDate (ISO format: YYYY-MM-DD)
- Date range filtering for orders
- Pagination for order collections
- Validation and structured error handling

## Tech Stack
- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA (Hibernate)
- H2 Database (file mode)
- Maven
- Postman (testing)

## How to Run
1. Open the project in IntelliJ (or any IDE)
2. Ensure Java 17 is selected
3. Run the Spring Boot application
4. API runs at:
   - http://127.0.0.1:8081

## H2 Console
- URL: http://127.0.0.1:8081/h2-console
- JDBC URL: jdbc:h2:file:./data/customerdb
- Username: sa
- Password: (empty)

## Key Endpoints

### Customers
- POST `/customers`
- GET `/customers`
- GET `/customers/{id}`
- DELETE `/customers/{id}`

### Orders (Customer → Orders)
- POST `/customers/{customerId}/orders`
- GET `/customers/{customerId}/orders`
- PUT `/customers/{customerId}/orders/{orderId}`
- DELETE `/customers/{customerId}/orders/{orderId}`

### Pagination
- GET `/customers/{customerId}/orders/paged?page=0&size=2`

### Date Filtering
- GET `/customers/{customerId}/orders/filter?start=2026-02-01&end=2026-02-28`

## Notes
- Order amounts use BigDecimal for accuracy.
- Validation ensures invalid input returns HTTP 400.
- Non-existent resources return HTTP 404 with meaningful messages.
