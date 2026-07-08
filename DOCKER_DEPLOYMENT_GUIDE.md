# Docker deployment guide

This document contains step-by-step Docker run commands for deploying the Robot Shop microservices one by one.

## 1. Create a shared network

```bash
docker network create robot-shop
```

## 2. Start infrastructure services

> Note: On your machine, the Docker CLI may warn about the legacy builder. The build syntax below is the correct form for this environment: `docker build -f <Dockerfile> <build-context>`.

### MongoDB

```bash
docker build -t robotshop/mongo:local -f ./mongo/Dockerfile ./mongo
docker run -d --name mongodb --network robot-shop -p 27017:27017 robotshop/mongo:local
```

### Redis

```bash
docker run -d --name redis --network robot-shop -p 6379:6379 redis:7-alpine
```

### RabbitMQ

```bash
docker run -d --name rabbitmq --network robot-shop -p 5672:5672 -p 15672:15672 rabbitmq:3.7-management-alpine
```

### MySQL

```bash
docker build -t robot-shop/mysql:local -f ./mysql/Dockerfile ./mysql
docker run -d --name mysql --network robot-shop -p 3306:3306 robot-shop/mysql:local
```

## 3. Deploy the application services

Each container listens on port 8080 inside the container, but we map that internal port to a different host port on your Mac. That is why Catalogue can use `-p 8081:8080` while User uses `-p 8082:8080` without conflict.

### Catalogue

```bash
docker build -t robotshop/catalogue:local -f ./catalogue/Dockerfile ./catalogue
docker run -d --name catalogue --network robot-shop -p 8081:8080 --env MONGO_URL=mongodb://mongodb:27017/catalogue robotshop/catalogue:local
```

### User

```bash
docker build -t robotshop/user:local -f ./user/Dockerfile ./user
docker run -d --name user --network robot-shop -p 8082:8080 --env REDIS_HOST=redis --env MONGO_URL=mongodb://mongodb:27017/users robotshop/user:local
```

### Cart

```bash
docker build -t robotshop/cart:local -f ./cart/Dockerfile ./cart
docker run -d --name cart --network robot-shop -p 8083:8080 --env REDIS_HOST=redis --env CATALOGUE_HOST=catalogue robotshop/cart:local
```

### Payment

```bash
docker build -t robotshop/payment:local -f ./payment/Dockerfile ./payment
docker run -d --name payment --network robot-shop -p 8084:8080 --env CART_HOST=cart --env USER_HOST=user --env PAYMENT_GATEWAY=https://paypal.com/ --env AMQP_HOST=rabbitmq robotshop/payment:local
```

### Shipping

```bash
docker build -t robotshop/shipping:local -f ./shipping/Dockerfile ./shipping
docker run -d --name shipping --network robot-shop -p 8085:8080 --env DB_HOST=mysql --env CART_ENDPOINT=cart robotshop/shipping:local
```

### Ratings

```bash
docker build -t robotshop/ratings:local -f ./ratings/Dockerfile ./ratings
docker run -d --name ratings --network robot-shop -p 8086:80 --env CATALOGUE_URL=http://catalogue:8080 --env PDO_URL='mysql:host=mysql;dbname=ratings;charset=utf8mb4' robotshop/ratings:local
```

### Dispatch

```bash
docker build -t robotshop/dispatch:local -f ./dispatch/Dockerfile ./dispatch
docker run -d --name dispatch --network robot-shop --env AMQP_HOST=rabbitmq robotshop/dispatch:local
```

### Web UI

```bash
docker build -t robotshop/web:local -f ./web/Dockerfile ./web
docker run -d --name web --network robot-shop -p 8080:8080 --env CATALOGUE_HOST=catalogue --env USER_HOST=user --env CART_HOST=cart --env SHIPPING_HOST=shipping --env PAYMENT_HOST=payment --env RATINGS_HOST=ratings robotshop/web:local
```

## 4. Verify the deployment

```bash
docker ps
```

Smoke-test with:

```bash
curl http://localhost:8081/health
curl http://localhost:8082/health
curl http://localhost:8083/health
curl http://localhost:8084/health
curl http://localhost:8085/health
curl http://localhost:8080/
```

## 5. Cleanup

```bash
docker rm -f $(docker ps -aq)
docker network rm robot-shop
```
