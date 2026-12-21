# ShopEase — Full-Stack E-Commerce Platform

A full-stack e-commerce application built with a **Spring Boot microservices backend** and a **Flutter frontend**, supporting product browsing, cart management, wishlist, order tracking, and online payments via Razorpay.

---

## Overview

ShopEase lets users browse products across multiple categories, manage a cart and wishlist, place orders (Cash on Delivery or online via Razorpay), and track order status in real time — from "Order Placed" through to "Delivered," updated automatically by a scheduled backend job.

The backend follows a **microservices architecture** with service discovery and centralized routing, so each domain (users, products, cart, orders, payments, wishlist) is independently deployable and scalable.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Flutter (Dart) — Web & Android |
| Backend | Java, Spring Boot |
| Service Discovery | Netflix Eureka |
| API Gateway | Spring Cloud Gateway |
| Database | MongoDB — one database per service (users, products, cart, wishlist, orders, payments) |
| Authentication | JWT (JSON Web Tokens) |
| Payments | Razorpay (Test Mode) |
| State Management | Provider (Flutter) |
| Build Tools | Maven (backend), Gradle (Android) |
| Version Control | Git & GitHub |

## Project Structure

```text
Ecommerce/
├── eureka-server/          service registry, every service registers here
├── api-gateway/            single entry point, routes /api/** to the right service
├── user-service/           signup, login, JWT issuing
├── product-service/        product catalogue and categories
├── cart-service/           cart items per user
├── wishlist-service/       saved products per user
├── order-service/          order placement and status updates
├── payment-service/        Razorpay order creation and signature verification
│
├── lib/                    Flutter app (models, screens, services)
├── android/  ios/  web/    Flutter platform targets
└── pubspec.yaml            Flutter dependencies
```

### How a request flows

```text
Flutter app  ->  api-gateway (8080)  ->  service (8021-8086)  ->  MongoDB
                      |
                      +-- looks up service addresses in eureka-server (8761)
```

## Getting Started

### Prerequisites
- Java 17+
- Maven
- Flutter SDK
- MongoDB running on `localhost:27017`
- A free [Razorpay](https://razorpay.com) test account (for payment testing)

### Backend Setup

1. Clone the repository:
   ```
   git clone https://github.com/snehanjali01/Ecommerce.git
   cd Ecommerce
   ```

2. The services read MongoDB and Eureka from `application.properties`, which point at
   `localhost` by default. The payment service reads its Razorpay test keys from the
   environment, so no key is stored in this repository:

   ```
   RAZORPAY_KEY_ID=<your test key id>
   RAZORPAY_KEY_SECRET=<your test key secret>
   ```

3. Start services in this order (each in its own terminal):
   ```
   eureka-server → api-gateway → user-service → product-service →
   cart-service → order-service → payment-service → wishlist-service
   ```

### Frontend Setup

```
# the Flutter app lives at the repository root
flutter pub get
flutter run -d chrome      * for web
flutter run                * for a connected Android device/emulator
```


## Security

- The payment service reads its Razorpay keys from `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`
  rather than from a committed file, so the secret never reaches this repository.
- Razorpay test keys are used throughout, so no real payment is processed. An earlier test key
  was committed by mistake and has since been regenerated and deactivated.
- The other `application.properties` files hold only local addresses (MongoDB on localhost and
  the Eureka registry), so they are committed to keep the project runnable after a clone.
- Passwords are hashed before they are stored, and protected endpoints require a JWT.

---

## License

This project was built for educational purposes as part of a personal learning project.
