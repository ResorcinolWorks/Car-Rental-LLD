# System Design: Car Rental System

This document outlines the system design for a comprehensive Car Rental System. It covers high-level architecture, database design, API design, and scalability considerations. This system is designed to handle the core operations of a car rental business, including vehicle management, customer reservations, and payment processing.

## 1. Requirements

### 1.1. Functional Requirements

-   **User Management:**
    -   Users should be able to create an account, log in, and manage their profile.
    -   Users should be able to view their booking history.
-   **Vehicle Management:**
    -   The system should support adding new vehicles, updating vehicle details (e.g., status, location), and removing vehicles.
    -   Admin users should be able to view all vehicles and their current status (available, booked, under maintenance).
-   **Search & Booking:**
    -   Users should be able to search for available vehicles based on location, date, and vehicle type.
    -   Users should be able to make a reservation for a specific vehicle.
    -   The system should confirm the reservation and update the vehicle's availability.
-   **Rental & Return:**
    -   Admin/Staff should be able to manage the pickup and return of vehicles.
    -   The system should calculate rental charges based on the duration and vehicle type.
-   **Payment Processing:**
    -   The system must support multiple payment methods (e.g., Credit Card, PayPal).
    -   It should securely process payments for bookings.
-   **Store Management:**
    -   The system should support multiple rental store locations.
    -   Each store will have its own inventory of vehicles.

### 1.2. Non-Functional Requirements

-   **Availability:** The system should be highly available (e.g., 99.9% uptime) to ensure users can make bookings at any time.
-   **Scalability:** The system should be able to handle a growing number of users, vehicles, and bookings without a degradation in performance.
-   **Reliability:** All bookings and payment transactions must be processed reliably. The system should be resilient to failures.
-   **Security:** User data and payment information must be stored and transmitted securely.
-   **Latency:** The search and booking operations should have low latency to provide a good user experience.

## 2. High-Level Design

The system is designed using a microservices architecture to ensure scalability, flexibility, and maintainability. Each service is responsible for a specific business capability.

### 2.1. System Architecture

```
+----------------+      +------------------------+      +-------------------+
|                |      |                        |      |                   |
|  Client (Web/ |----->|  API Gateway / Load    |----->|   Microservices   |
|     Mobile)    |      |       Balancer       |      |                   |
|                |      |                        |      |                   |
+----------------+      +------------------------+      +-------------------+
                                                          |
             +--------------------------------------------+
             |
             v
  +--------------------+   +---------------------+   +---------------------+
  |   User Service     |   |  Vehicle Service    |   |   Booking Service   |
  | (Handles Users,    |   | (Manages Vehicle    |   | (Handles            |
  |  Authentication)   |   |   Inventory)        |   |  Reservations)      |
  +--------------------+   +---------------------+   +---------------------+
           |                        |                        |
           v                        v                        v
  +--------------------+   +---------------------+   +---------------------+
  |    Database        |   |    Database         |   |    Database         |
  |   (User DB)        |   |   (Vehicle DB)      |   |   (Booking DB)      |
  +--------------------+   +---------------------+   +---------------------+

```

### 2.2. Components

-   **Client:** A web or mobile application that provides the user interface for customers and admins.
-   **API Gateway:** A single entry point for all client requests. It routes requests to the appropriate microservice, and can also handle concerns like authentication, logging, and rate limiting.
-   **Load Balancer:** Distributes incoming traffic across multiple instances of the microservices to ensure high availability and reliability.
-   **User Service:** Manages user registration, login, profile management, and authentication.
-   **Vehicle Service:** Manages the vehicle inventory, including adding new vehicles, updating details, and tracking availability.
-   **Booking Service:** Handles the core booking logic, including creating reservations, calculating costs, and managing the booking lifecycle.
-   **Payment Service:** Integrates with payment gateways to process payments for bookings.
-   **Database:** Each microservice has its own dedicated database to ensure loose coupling.

## 3. API Design (RESTful APIs)

### User Service
-   `POST /api/users/register`: Register a new user.
-   `POST /api/users/login`: Authenticate a user and get a token.
-   `GET /api/users/profile`: Get the profile of the logged-in user.
-   `GET /api/users/bookings`: Get booking history for the user.

### Vehicle Service
-   `GET /api/vehicles/search`: Search for available vehicles. (Query params: `location`, `startDate`, `endDate`, `type`)
-   `GET /api/vehicles/{vehicleId}`: Get details of a specific vehicle.
-   `POST /api/vehicles`: (Admin) Add a new vehicle.

### Booking Service
-   `POST /api/bookings`: Create a new booking.
-   `GET /api/bookings/{bookingId}`: Get details of a booking.
-   `POST /api/bookings/{bookingId}/cancel`: Cancel a booking.

### Payment Service
-   `POST /api/payments`: Process a payment for a booking.

## 4. Database Design

A relational database (like PostgreSQL or MySQL) is a good choice for this system due to the structured nature of the data and the need for transactional integrity.

### Schema Diagram

-   **Users** (`user_id`, `name`, `email`, `password_hash`, `created_at`)
-   **Vehicles** (`vehicle_id`, `store_id`, `type`, `make`, `model`, `year`, `license_plate`, `status`, `daily_rate`)
-   **Stores** (`store_id`, `name`, `location_id`)
-   **Locations** (`location_id`, `address`, `city`, `state`, `zip_code`)
-   **Bookings** (`booking_id`, `user_id`, `vehicle_id`, `start_date`, `end_date`, `total_cost`, `status`, `created_at`)
-   **Payments** (`payment_id`, `booking_id`, `amount`, `payment_method`, `status`, `transaction_id`, `created_at`)

Relationships:
-   `Users` to `Bookings` (One-to-Many)
-   `Stores` to `Vehicles` (One-to-Many)
-   `Locations` to `Stores` (One-to-One)
-   `Vehicles` to `Bookings` (One-to-Many)
-   `Bookings` to `Payments` (One-to-One)

## 5. Low-Level Design

The LLD is based on the provided Java code. It follows key Object-Oriented Design principles.

### 5.1. Class Diagram (Simplified)

```
+------------------+        +-------------------+
|   RentalSystem   |<>----->|   RentalStore     |
+------------------+        +-------------------+
        |                          |
        |                          |<>----...--+
        v                          v           |
+------------------+        +----------------+ |
| ReservationManager|<>----->|  Reservation   | |
+------------------+        +----------------+ |
        |                          |           |
        v                          |           v
+------------------+        +------+------+ +-----------+
|  PaymentProcessor|        |    User     | |  Vehicle  |
+------------------+        +-------------+ +-----------+
        |                                    ^
        |                                    |
+------------------+            +---------------------------+
| PaymentStrategy  |<|----------| (CreditCard, Paypal, etc) |
+------------------+            +---------------------------+
```

### 5.2. Design Patterns

The existing codebase effectively uses several design patterns:

-   **Factory Pattern (`VehicleFactoryPattern`):**
    -   `VehicleFactory` is used to create different types of vehicles (`LuxuryVehicle`, `SUVVehicle`, `EconomyVehicle`).
    -   This decouples the client code from the concrete vehicle classes, making it easy to add new vehicle types without changing the creation logic.

-   **Strategy Pattern (`paymentStrategyPattern`):**
    -   `PaymentStrategy` interface defines a common method for payment processing.
    -   Concrete strategies (`CreditCardPayment`, `PaypalPayment`, `CashPayment`) implement this interface.
    -   `PaymentProcessor` uses a `PaymentStrategy` to process payments, allowing the payment algorithm to be selected at runtime.

## 6. Scalability and Availability

### 6.1. Load Balancing
-   As shown in the HLD, a load balancer distributes traffic across multiple instances of each microservice. This prevents any single server from becoming a bottleneck and improves fault tolerance.

### 6.2. Database Scaling
-   **Read Replicas:** For read-heavy operations like searching for vehicles, read replicas can be used to distribute the load on the database.
-   **Sharding:** As the data grows, the database can be sharded based on `user_id` or `location_id` to distribute the data across multiple database servers.

### 6.3. Caching
-   **Redis/Memcached:** A distributed cache can be used to store frequently accessed data, such as vehicle details, location information, and user session data. This reduces latency and decreases the load on the database.

## 7. Future Improvements

-   **Real-time Notifications:** Implement push notifications (using WebSockets or a service like Firebase) to alert users about booking confirmations, reminders, etc.
-   **Review and Rating System:** Allow users to rate vehicles and leave reviews.
-   **Dynamic Pricing:** Implement a dynamic pricing model based on demand, seasonality, and vehicle availability.
-   **Integration with Maps:** Integrate with a mapping service (like Google Maps) to show store locations and vehicle tracking.
-   **Analytics:** Build a data pipeline to collect and analyze data on bookings, user behavior, and vehicle performance to generate business insights.
