# Product Service

Welcome to **Product Service**, a lightweight Spring Boot microservice that provides a robust RESTful API for managing product data. Designed for simplicity and extensibility, this service offers full CRUD operations, clear documentation, and Docker support to get you up and running in minutes.

***

## 🚀 Table of Contents

- [✨ Features](#%E2%9C%A8-features)
- [🛠️ Tech Stack](#%F0%9F%9B%A0%EF%B8%8F-tech-stack)
- [📁 Project Structure](#%F0%9F%93%81-project-structure)
- [⚙️ Getting Started](#%E2%9A%99%EF%B8%8Fgetting-started)
    - [Prerequisites](#prerequisites)
    - [Option A: Run with Docker Compose](#option-a-run-with-docker-compose)
    - [Option B: Run Locally Without Docker](#option-b-run-locally-without-docker)
- [💻 API Endpoints](#%F0%9F%92%BB-api-endpoints)
- [🐳 Docker Support](#%F0%9F%90%B3-docker-support)
- [✅ Testing](#%E2%9C%85-testing)
- [🤝 Contributing](#%F0%9F%A4%9D-contributing)
- [📄 License](#%F0%9F%93%84-license)
- [📬 Contact](#%F0%9F%93%AC-contact)

***

## ✨ Features

- **CRUD Operations**: Create, read, update, and delete products via RESTful endpoints.
- **Validation**: Input validation with meaningful error responses.
- **Error Handling**: Global exception handling for clean API responses.
- **In-Memory \& Persistent Storage**: Default H2 in-memory database; easily switch to PostgreSQL or MySQL.
- **Swagger UI**: Auto-generated API documentation.
- **Dockerized**: One-command Docker support for local development and deployment.
- **Unit \& Integration Tests**: Ensures reliability and guards against regressions.

***

## 🛠️ Tech Stack

| Component | Technology               |
| :-- |:-------------------------|
| Language | Java 21                  |
| Framework | Spring Boot 3.x          |
| Build Tool | Maven                    |
| Database (Dev) | MongoDB                  |
| Database (Prod) | PostgreSQL / MySQL       |
| API Documentation | Springdoc OpenAPI        |
| Containerization | Docker \& Docker Compose |
| Testing | JUnit 5, Mockito         |


***

## 📁 Project Structure

```
product-service/
├── src/
│   ├── main/
│   │   ├── java/com/example/productservice/
│   │   │   ├── controller/       # REST controllers
│   │   │   ├── dto/              # Data Transfer Objects
│   │   │   ├── exception/        # Custom exceptions & handlers
│   │   │   ├── model/            # JPA entities or Mongo documents
│   │   │   ├── repository/       # Spring Data repositories
│   │   │   ├── service/          # Business logic
│   │   │   └── ProductServiceApplication.java
│   │   └── resources/
│   │       ├── application.yml   # Configuration
│   │       └── data.sql          # Sample data (H2)
│   └── test/
│       ├── java/com/example/productservice/
│       │   ├── controller/       # API tests
│       │   └── service/          # Unit tests
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md
```


***

## ⚙️ Getting Started

### Prerequisites

- Java 21 or higher
- Maven 3.6+
- Docker \& Docker Compose


### Option A: Run with Docker Compose

1. **Clone the repository**

```bash
git clone https://github.com/GauravSrivastava/product-service.git
cd product-service
```

2. **Start MongoDB via Docker Compose**

```bash
docker-compose up -d
```

3. **Build and run the application**

```bash
mvn clean install
mvn spring-boot:run
```


The service will start on **`http://localhost:8080`**, and MongoDB will be available at **`localhost:27017`**.

### Option B: Run Locally Without Docker

If you already have a MongoDB instance running locally:

1. **Ensure MongoDB is running** on `localhost:27017` with credentials from `docker-compose.yml` (`root`/`example`).
2. **Clone, build, and run**

```bash
git clone https://github.com/GauravSrivastava/product-service.git
cd product-service
mvn clean install
mvn spring-boot:run
```


***

## 💻 API Endpoints

| Method | Endpoint | Description |
| :-- | :-- | :-- |
| GET | /api/products | Retrieve all products |
| GET | /api/products/{id} | Retrieve product by ID |
| POST | /api/products | Create a new product |
| PUT | /api/products/{id} | Update an existing product |
| DELETE | /api/products/{id} | Delete a product |

### Sample Request \& Response

- **Create Product**

```bash
POST /api/products
Content-Type: application/json

{
  "name": "Wireless Mouse",
  "description": "Ergonomic Bluetooth mouse",
  "price": 29.99
}
```

- **Response**

```json
{
  "id": 1,
  "name": "Wireless Mouse",
  "description": "Ergonomic Bluetooth mouse",
  "price": 29.99,
  "createdAt": "2025-10-11T00:00:00"
}
```


Swagger UI is available at:

```
http://localhost:8080/swagger-ui/index.html
```


***

## 🐳 Docker Support

1. **Build Docker image**

```bash
docker build -t product-service .
```

2. **Run with Docker Compose**

```bash
docker-compose up -d
```


***

## ✅ Testing

- **Unit \& Integration Tests**

```bash
mvn test
```

- Coverage reports: `target/site/jacoco/index.html`

***

## 🤝 Contributing

Contributions are welcome! Please:

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m "Add YourFeature"`)
4. Push to your branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

Ensure tests pass and coding style is consistent.

***


