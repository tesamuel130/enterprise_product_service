# Product Service API

![CI](https://github.com/tesamuel130/enterprise_product_service/actions/workflows/ci.yml/badge.svg)

## RESTful Product Catalogue API (Lab 2)
This is the product-service component of the Enterprise Application Development architecture.

### Setup Instructions
1. Clone the repository:
   ```bash
   git clone git@github.com:tesamuel130/enterprise_product_service.git
   cd enterprise_product_service
   ```
2. Ensure you have **Java 25** installed. Set your `JAVA_HOME` appropriately.
3. Run the application using the included Maven wrapper:
   ```bash
   export JAVA_HOME=/path/to/your/jdk-25
   ./mvnw spring-boot:run
   ```
4. Run the integration test suite:
   ```bash
   export JAVA_HOME=/path/to/your/jdk-25
   ./mvnw test
   ```

### API Endpoints

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/products` | List all products |
| `GET` | `/api/v1/products/{id}` | Get product by ID |
| `POST` | `/api/v1/products` | Create a new product (Validates body) |
| `PUT` | `/api/v1/products/{id}` | Update an existing product |
| `DELETE` | `/api/v1/products/{id}` | Delete a product |

### Swagger UI & API Documentation
Once the application is running on port 8080, view the interactive OpenAPI documentation at:
- **Swagger UI**: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- **OpenAPI JSON**: [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs)

### Features Implemented
- Java 25 & Spring Boot 4
- H2 In-Memory Database
- DTO Pattern mappings (`ProductRequest` / `ProductResponse`)
- Springdoc OpenAPI (Swagger) integration
- RFC 9457 Global Error Handling (`ProblemDetail`)
- End-to-end MockMvc Integration Tests
- Postman Collection (`postman/product-service-lab2.json`)
- GitHub Actions CI Pipeline
