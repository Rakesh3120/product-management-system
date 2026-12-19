# Product Management System

A RESTful Product Management API built with Java 17, Spring Boot 3, Spring Data JPA, Hibernate, Bean Validation and MySQL.

## Features
- Create, read, update and delete products
- Category-wise search using JPQL `@Query`
- Pagination and sorting using `Pageable` / `PageRequest`
- Request validation using Jakarta Bean Validation
- Centralized exception handling
- Appropriate HTTP status codes

## Requirements
- JDK 17+
- Maven 3.6+
- MySQL 8+
- Postman (or curl)

## Run the project

1. Create the database (optional; the JDBC URL also creates it):
   ```sql
   CREATE DATABASE product_db;
   ```
2. Open `src/main/resources/application.properties` and update the MySQL username/password, or set environment variables:
   - `DB_URL`
   - `DB_USERNAME`
   - `DB_PASSWORD`
3. From the project root, run:
   ```bash
   mvn spring-boot:run
   ```
4. Application base URL: `http://localhost:8080`

Example Windows PowerShell environment setup:
```powershell
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_mysql_password"
mvn spring-boot:run
```

## API endpoints

| Method | Endpoint | Description | Success status |
|---|---|---|---|
| POST | `/api/products` | Create product | 201 Created |
| GET | `/api/products` | List products with pagination/sorting | 200 OK |
| GET | `/api/products/{id}` | Get product by ID | 200 OK |
| PUT | `/api/products/{id}` | Update product | 200 OK |
| DELETE | `/api/products/{id}` | Delete product | 204 No Content |
| GET | `/api/products/category/{category}` | Search by category | 200 OK |

### Create product
`POST http://localhost:8080/api/products`

```json
{
  "name": "Samsung Galaxy S25",
  "description": "Flagship smartphone",
  "price": 75000.00,
  "quantity": 10,
  "category": "Electronics"
}
```

### List, paginate and sort
`GET http://localhost:8080/api/products?page=0&size=5&sortBy=price&direction=asc`

- `page` is zero-based (default `0`)
- `size` must be between 1 and 100 (default `10`)
- `sortBy` supports `id`, `name`, `price`, `quantity`, `category`
- `direction` supports `asc` or `desc`

### Search by category
`GET http://localhost:8080/api/products/category/Electronics?page=0&size=10`

Category comparison is case-insensitive.

### Get product
`GET http://localhost:8080/api/products/1`

### Update product
`PUT http://localhost:8080/api/products/1`

Use the same JSON structure as Create Product.

### Delete product
`DELETE http://localhost:8080/api/products/1`

## HTTP status codes
- `201 Created`: product created
- `200 OK`: successful retrieval or update
- `204 No Content`: product deleted
- `400 Bad Request`: validation or invalid query parameter
- `404 Not Found`: product ID does not exist
- `409 Conflict`: database integrity conflict
- `500 Internal Server Error`: unexpected server error

## Project structure
```text
src/main/java/com/example/productmanagement/
├── ProductManagementApplication.java
├── controller/
│   └── ProductController.java
├── dto/
│   └── ProductRequest.java
├── entity/
│   └── Product.java
├── exception/
│   ├── GlobalExceptionHandler.java
│   └── ProductNotFoundException.java
├── repository/
│   └── ProductRepository.java
└── service/
    └── ProductService.java
```

## Notes
- Hibernate creates/updates the `products` table automatically with `spring.jpa.hibernate.ddl-auto=update`.
- For a production system, use Flyway/Liquibase migrations, externalized secrets, DTO response models, authentication/authorization, and automated tests.
- This project is a learning/submission starter. Configure your own database credentials and run/test it in your environment before submitting.
