# Microservice inventory

This note summarizes the main services in the repository, their source files, their runtime dependencies on other services, and the environment variables they use.

## 1. Web / Edge UI
- Purpose: Nginx-based frontend that serves static assets and proxies API calls.
- Source files:
  - [web/Dockerfile](web/Dockerfile)
  - [web/default.conf.template](web/default.conf.template)
  - [web/entrypoint.sh](web/entrypoint.sh)
- Depends on:
  - Catalogue via `/api/catalogue/`
  - User via `/api/user/`
  - Cart via `/api/cart/`
  - Shipping via `/api/shipping/`
  - Payment via `/api/payment/`
  - Ratings via `/api/ratings/`
- Environment variables:
  - `CATALOGUE_HOST` (default: `catalogue`)
  - `USER_HOST` (default: `user`)
  - `CART_HOST` (default: `cart`)
  - `SHIPPING_HOST` (default: `shipping`)
  - `PAYMENT_HOST` (default: `payment`)
  - `RATINGS_HOST` (default: `ratings`)
  - `INSTANA_SERVICE_NAME` (default: `nginx-web`)
  - `INSTANA_EUM_KEY`
  - `INSTANA_EUM_REPORTING_URL`

## 2. Catalogue
- Purpose: Product catalog service backed by MongoDB.
- Source files:
  - [catalogue/server.js](catalogue/server.js)
  - [catalogue/Dockerfile](catalogue/Dockerfile)
  - [catalogue/package.json](catalogue/package.json)
- Depends on:
  - MongoDB for product storage
- Environment variables:
  - `MONGO_URL` (default: `mongodb://mongodb:27017/catalogue`)
  - `CATALOGUE_SERVER_PORT` (default: `8080`)
  - `GO_SLOW` (optional delay for slow responses)

## 3. User
- Purpose: User account and order history service backed by MongoDB and Redis.
- Source files:
  - [user/server.js](user/server.js)
  - [user/Dockerfile](user/Dockerfile)
  - [user/package.json](user/package.json)
- Depends on:
  - MongoDB for users and orders
  - Redis for anonymous-user counter
- Environment variables:
  - `MONGO_URL` (default: `mongodb://mongodb:27017/users`)
  - `REDIS_HOST` (default: `redis`)
  - `USER_SERVER_PORT` (default: `8080`)

## 4. Cart
- Purpose: Shopping-cart service backed by Redis and calling Catalogue for product lookups.
- Source files:
  - [cart/server.js](cart/server.js)
  - [cart/Dockerfile](cart/Dockerfile)
  - [cart/package.json](cart/package.json)
- Depends on:
  - Redis for cart persistence
  - Catalogue for product validation and price/name lookup
- Environment variables:
  - `REDIS_HOST` (default: `redis`)
  - `CATALOGUE_HOST` (default: `catalogue`)
  - `CART_SERVER_PORT` (default: `8080`)

## 5. Payment
- Purpose: Payment workflow service that validates carts, calls the payment gateway, publishes orders to RabbitMQ, and updates user/cart state.
- Source files:
  - [payment/payment.py](payment/payment.py)
  - [payment/rabbitmq.py](payment/rabbitmq.py)
  - [payment/Dockerfile](payment/Dockerfile)
  - [payment/payment.ini](payment/payment.ini)
- Depends on:
  - User service for checking users and storing order history
  - Cart service for cart validation and deletion
  - RabbitMQ for order publication
  - External payment gateway (`PAYMENT_GATEWAY`)
- Environment variables:
  - `CART_HOST` (default: `cart`)
  - `USER_HOST` (default: `user`)
  - `PAYMENT_GATEWAY` (default: `https://paypal.com/`)
  - `PAYMENT_DELAY_MS` (default: `0`)
  - `SHOP_PAYMENT_PORT` (default: `8080`)
  - `AMQP_HOST` (used by RabbitMQ publisher, default: `rabbitmq`)

## 6. Shipping
- Purpose: Shipping calculator service backed by MySQL and calling the cart service on confirmation.
- Source files:
  - [shipping/src/main/java/com/instana/robotshop/shipping/Controller.java](shipping/src/main/java/com/instana/robotshop/shipping/Controller.java)
  - [shipping/src/main/java/com/instana/robotshop/shipping/JpaConfig.java](shipping/src/main/java/com/instana/robotshop/shipping/JpaConfig.java)
  - [shipping/src/main/resources/application.properties](shipping/src/main/resources/application.properties)
  - [shipping/pom.xml](shipping/pom.xml)
- Depends on:
  - MySQL database for city/code data
  - Cart service for adding shipping information to a cart
- Environment variables:
  - `CART_ENDPOINT` (default: `cart`)
  - `DB_HOST` (default: `mysql`)

## 7. Ratings
- Purpose: Ratings API backed by MySQL and calling Catalogue to validate SKUs.
- Source files:
  - [ratings/html/index.php](ratings/html/index.php)
  - [ratings/html/src/Kernel.php](ratings/html/src/Kernel.php)
  - [ratings/html/src/Controller/RatingsApiController.php](ratings/html/src/Controller/RatingsApiController.php)
  - [ratings/html/src/Service/CatalogueService.php](ratings/html/src/Service/CatalogueService.php)
  - [ratings/html/src/Service/RatingsService.php](ratings/html/src/Service/RatingsService.php)
  - [ratings/html/src/Database.php](ratings/html/src/Database.php)
  - [ratings/Dockerfile](ratings/Dockerfile)
- Depends on:
  - MySQL for ratings data
  - Catalogue service for SKU existence checks
- Environment variables:
  - `CATALOGUE_URL` (default: `http://catalogue:8080`)
  - `PDO_URL` (default: `mysql:host=mysql;dbname=ratings;charset=utf8mb4`)
  - `APP_ENV` (default: `dev` in the entry script)

## 8. Dispatch
- Purpose: RabbitMQ consumer that processes orders and creates tracing spans.
- Source files:
  - [dispatch/main.go](dispatch/main.go)
  - [dispatch/Dockerfile](dispatch/Dockerfile)
  - [dispatch/docker-compose.yaml](dispatch/docker-compose.yaml)
- Depends on:
  - RabbitMQ queue `orders`
- Environment variables:
  - `AMQP_HOST` (default: `rabbitmq`)
  - `DISPATCH_ERROR_PERCENT` (default: `0`)

## Supporting infrastructure used by the services
- Redis
- MongoDB
- MySQL
- RabbitMQ
- Nginx