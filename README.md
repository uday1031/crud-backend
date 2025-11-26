# CRUD Backend Application - Java Spring Boot

A simple RESTful API backend application with CRUD (Create, Read, Update, Delete) operations built with Spring Boot.

## Features

- ✅ Create new items
- ✅ Read all items
- ✅ Read a single item by ID
- ✅ Update existing items
- ✅ Delete items
- ✅ Search items by name
- ✅ In-memory H2 database
- ✅ Input validation

## Prerequisites

- Java 17 or higher
- Maven 3.6 or higher

## Setup Instructions

1. **Navigate to the project directory:**
   ```bash
   cd crud-backend-java
   ```

2. **Build the project:**
   ```bash
   mvn clean install
   ```

3. **Run the application:**
   ```bash
   mvn spring-boot:run
   ```

   Or run the JAR file:
   ```bash
   java -jar target/crud-backend-1.0.0.jar
   ```

4. **The application will start on:** `http://localhost:8080`

## API Endpoints

### Base URL: `http://localhost:8080/api/items`

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/items` | Create a new item |
| GET | `/api/items` | Get all items |
| GET | `/api/items/{id}` | Get item by ID |
| PUT | `/api/items/{id}` | Update an item |
| DELETE | `/api/items/{id}` | Delete an item |
| GET | `/api/items/search?name={name}` | Search items by name |

## API Usage Examples

### 1. Create Item (POST)
```bash
POST http://localhost:8080/api/items
Content-Type: application/json

{
  "name": "Laptop",
  "description": "Gaming laptop with RTX 3080",
  "price": 1299.99
}
```

### 2. Get All Items (GET)
```bash
GET http://localhost:8080/api/items
```

### 3. Get Item by ID (GET)
```bash
GET http://localhost:8080/api/items/1
```

### 4. Update Item (PUT)
```bash
PUT http://localhost:8080/api/items/1
Content-Type: application/json

{
  "name": "Updated Laptop",
  "description": "Updated description",
  "price": 1399.99
}
```

### 5. Delete Item (DELETE)
```bash
DELETE http://localhost:8080/api/items/1
```

### 6. Search Items (GET)
```bash
GET http://localhost:8080/api/items/search?name=laptop
```

## Testing with cURL

### Create Item
```bash
curl -X POST http://localhost:8080/api/items \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Laptop\",\"description\":\"Gaming laptop\",\"price\":1299.99}"
```

### Get All Items
```bash
curl http://localhost:8080/api/items
```

### Get Item by ID
```bash
curl http://localhost:8080/api/items/1
```

### Update Item
```bash
curl -X PUT http://localhost:8080/api/items/1 \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Updated Laptop\",\"description\":\"New description\",\"price\":1399.99}"
```

### Delete Item
```bash
curl -X DELETE http://localhost:8080/api/items/1
```

## H2 Database Console

Access the H2 database console at: `http://localhost:8080/h2-console`

- **JDBC URL:** `jdbc:h2:mem:testdb`
- **Username:** `sa`
- **Password:** (leave empty)

## Project Structure

```
crud-backend-java/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/crud/
│   │   │       ├── CrudBackendApplication.java
│   │   │       ├── controller/
│   │   │       │   └── ItemController.java
│   │   │       ├── model/
│   │   │       │   └── Item.java
│   │   │       └── repository/
│   │   │           └── ItemRepository.java
│   │   └── resources/
│   │       └── application.properties
├── pom.xml
└── README.md
```

## Technologies Used

- **Spring Boot 3.2.0** - Framework
- **Spring Data JPA** - Data persistence
- **H2 Database** - In-memory database
- **Maven** - Build tool
- **Java 17** - Programming language

## Notes

- The database is in-memory (H2), so data will be lost when the application restarts
- To persist data, you can change the database configuration in `application.properties` to use MySQL, PostgreSQL, etc.

