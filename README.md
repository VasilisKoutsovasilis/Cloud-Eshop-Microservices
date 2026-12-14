# **Cloud E-shop Microservices**

A containerized e-commerce application built using a microservices architecture. The project consists of independent product and order services, separate PostgreSQL databases, asynchronous communication through Apache Kafka and a Keycloak-based authentication flow.

The application provides a web interface for customers to browse products, manage their shopping carts and track order status. Sellers can manage their product listings through a separate interface and insert or restock products.

>Project Scope: This is an academic project build for the purposes of the course "Services in the Cloud and the Fog"/COMP 513 of the Technical University of Crete. The project was deployed to a server using the Google Cloud Engine.

## Features

- **Product Management**: Create, retrieve, search, update and delete products.
- **Shopping Cart**: Browse the product catalogue, add items to your cart, adjust quantities and calculate the order total.
- **Order Management**: Submit Orders and retrieve order history.
- **Asynchronous Order Processing**: Uses Kafka to coordinate inventory checks and order-status updates between backend services.
- **Inventory Management**: Check product availability and update stock quantities during order processing.
- **Identity Management**: Keycloak integrated with customer and seller roles.
- **Separate Databases**: Maintains independent PostgreSQL databases for product and orders.
- **Containerized deployment**: Run the application and its supporting infrastructure using Docker Compose.

## Architecture

The application is composed of a frontend, two independent backend services, and supporting infrastructure.

### High-Level Architecture

![alt text](ArchitectureFlowchart.jpeg)

### Main Components

|Component|Responsibility|
|---------|--------------|
|Frontend|Browser-based e-commerce interface served by Nginx|
|Order Service|Handles order creation, retrieval, and status updates|
|Product Service|Handles product management, image uploads, and inventory operations|
|Order PostgreSQL|Stores orders and their associated products|
|Product PostgreSQL|Stores product information and available stock|
|Apache Kafka|Enables asynchronous communication between backend services|
|Keycloak|Provides identity and role-management functionality|
|Zookeeper|Provides coordination for the configured Kafka deployment|


## Asynchronous Order Processing

One of the main architectural aspects of this project is the communication between the Order and Product services through Kafka.

The order-processing workflow is:

1. A customer selects products and submits an order through the frontend.
2. The Order Service receives the request through its REST API.
3. The order and its associated products are stored in the Order PostgreSQL database with an initial Pending status.
4. The Order Service publishes an order event to the Kafka topic ordersProducer.
5. The Product Service consumes the event and checks whether the requested product quantities are available.
6. If the requested quantities are available, the Product Service updates the corresponding inventory quantities and publishes an Accepted result. Otherwise, it publishes a Rejected result.
7. The result is sent through the Kafka topic productsProducer.
8. The Order Service consumes the result and updates the corresponding order status in the database.

This approach separates order submission from inventory processing and demonstrates event-driven communication between independent services.

## Technology Stack

|Category|Technologies|
|----------|----------|
|Frontend|HTML, CSS, JavaScript|
|Backend|Node.js, Express.js|
|Database|PostgreSQL, MySQL|
|Messaging|Apache Kafka, KafkaJS|
|Identity Management|Keycloak, OpenID Connect|
|Containerization|Docker, Docker Compose|
|Web Server|Nginx|
|Supporting Tools|Zookeeper, Confluent Control Center, phpMyAdmin|

## Repository Structure

```
Cloud-Eshop-Microservices/
│
├── Frontend/
│   ├── src/
│   │   ├── auth.js
│   │   ├── main.js
│   │   ├── cart.js
│   │   ├── orders.js
│   │   ├── products.js
│   │   └── styles.css
│   ├── index.html
│   ├── main.html
│   ├── cart.html
│   ├── orders.html
│   ├── products.html
│   └── Dockerfile
│
├── orderBackend/
│   ├── src/
│   │   └── order/
│   │       ├── orderController.js
│   │       ├── orderKafka.js
│   │       └── orderRoutes.js
│   ├── orderDB.js
│   ├── orderServer.js
│   ├── package.json
│   └── Dockerfile
│
├── productsBackend/
│   ├── src/
│   │   └── product/
│   │       ├── productController.js
│   │       ├── productKafka.js
│   │       └── productRoutes.js
│   ├── productDB.js
│   ├── productServer.js
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yaml
├── keycloak.sql
├── realm-export.json
├── order_db_init.sql
├── product_db_init.sql
└── LICENSE
```

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Git
- Docker
- Docker Compose

### 1. Clone the repository

```
git clone https://github.com/VasilisKoutsovasilis/Cloud-Eshop-Microservices.git

cd Cloud-Eshop-Microservices
```

### 2. Build and start the application

Run the following command from the project root:

```
docker compose up --build -d
```

This builds the frontend and backend images and starts the services defined in the Docker Compose configuration.

Check the status of the containers:

```
docker compose ps
```

To inspect application logs:

```
docker compose logs -f
```

### 3. Configure Keycloak

The repository includes a Keycloak realm configuration file named realm-export.json.

The current Docker Compose configuration starts Keycloak in development mode but does not automatically import this realm.

To configure it:

1. Open the Keycloak Admin Console at http://localhost:8182.
2. Log in using the administrator credentials configured in docker-compose.yaml.
3. Import realm-export.json as a new realm.
4. Create user accounts in the eshop-app realm.
5. Assign the appropriate realm role to each account: 
   - customer for customer accounts.
   - seller for seller accounts.

The sample product records are associated with seller usernames steve and mary. To manage those seeded products, create matching seller accounts or add new products using your own seller account.

### 4. Access the application

Once the containers are running, the services are available at:

|Service|URL|
|-------|---|
|Frontend|http://localhost:7777|
|Orders Backend|http://localhost:3333|
|Products Backend|http://localhost:4444|
|Orders Database|http://localhost:5555|
|Products Database|http://localhost:6666|
|Keycloak|http://localhost:8182|
|Kafka Control Center|http://localhost:9021|

### 5. Stop the application

To stop and remove the running containers:

```
docker compose down
```

The configured database and image data directories are mounted on the host and are retained when the containers are removed.

## REST API

### Product Service

Base URL:

```
http://localhost:4444/api
```

|Method|Endpoint|Description|
|------|--------|-----------|
|GET|/products|Retrieve all products|
|GET|/products/id|Retrieve a product by id|
|GET|/products/tsearch/:title|Search products by title|
|GET|/products/usersearch/:username|Retrieve products associated with a seller|
|POST|/products|Register a new product|
|POST|/products/:id|Update product price and quantity|
|DELETE|/products/:id|Delete a product|

Product registration uses multipart form data with the following fields:

- title
- image
- price
- quantity
- username

### Order Service

Base URL:

```
http://localhost:3333/api
```
|Method|Endpoint|Description|
|------|--------|-----------|
|GET|/orders|Retrieve all orders|
|GET|/orders/:username|Retrieve orders for a specific user|
|POST|/orders|Submit a new order|

Example order request:
```
curl -X POST http://localhost:3333/api/orders \
  -H "Content-Type: application/json" \
  -d '{
    "products": [
      {
        "title": "Android Smartphone",
        "amount": 1,
        "product_id": 1
      }
    ],
    "total_price": 250,
    "status": "Pending",
    "username": "customer1"
  }'
```
The initial order status is Pending. It is subsequently updated through the Kafka-based processing workflow.

## Database Design

The application uses separate PostgreSQL databases to maintain service-level data separation.

**Product Database**

Stores product information, including:

- Product ID
- Title
- Image
- Price
- Available quantity
- Seller username

**Order Database**

Stores order information and associated order items.

The main tables are:

- **orders**: stores order ID, total price, status, and customer username.
- **order_products**: stores the products associated with each order, including product title, quantity, and product ID.

The repository includes SQL initialization scripts for both databases.

## Security and Known Limitations

This repository is configured as a local development/demo application. A few areas should be addressed before production deployment:

## License

This project includes a [LICENSE](LICENSE) file. Please refer to it for the applicable licensing terms.
