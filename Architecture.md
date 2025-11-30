<div align="center">
<img src="https://github.com/mihavo/beacon/blob/f620dfb40b6dccabd3e03d01e413c24a7e3ef9ab/docs/assets/beacon_arch.png" alt="Architecture Diagram" width="1200px">
</div>

<br/>

> [!NOTE]
> You can checkout the full architecture diagram [here](https://excalidraw.com/#json=vHevi_RthQ1ICYDar8HZQ,zESLazLGbJOMtMwH26pZUg)

## Overview

Beacon is designed using a microservices architecture to ensure separation of concerns, scalability, and maintainability.
It consists of the following services:

- **API Gateway** : The entry point for all client requests, responsible for routing and load balancing.
- **Service Registry**: Maintains a list of available services and their instances for dynamic discovery.
- **Auth Service** : Manages user authentication.
- **User Service** : Handles user accounts.
- **Location Service** : Manages real-time location data. It is responsible for both receiving & streaming location updates to clients.
- **History Service**: Responsible for receiving and storing historical location data.
- **Map Service**: Provides locations of connected users on a map using bounding box queries.
- **Geofencing Service** : Manages geofences and triggers notifications when users enter or approach geofenced areas.
- **Notification Service** : Subscribes users to geofence updates and sends push notifications via Firebase Cloud Messaging.

## Infrastructure

- **PostgreSQL with TimescaleDB** : Used by the History service to store historical location data efficiently and process analytics queries.
- **PostGIS**: An extension of PostgreSQL used by the map & history services for geospatial queries.
- **Neo4j** : Used by the User service to manage user relationships and connections.
- **Redis** : Used for caching frequently accessed data (primarily locations & timestamps).
- **Apache Kafka** : Used for event-driven communication between services.
- **WebSockets**: Used between the mobile client and the user service for realtime user search.
- **gRPC** : Used for communication between microservices to ensure low latency and high performance.
- **Firebase Cloud Messaging** : Used by the Notification service to subscribe mobile clients & send geofence push notifications.
- **Prometheus & Grafana** : Used for metrics collection and visualization.

## Common Modules

To avoid code duplication across services, there are 2 common modules that are not standalone services, but dependencies used by the beacon modules:

### Core

Core contains all the shared data models & service definitions used across services:

- Protobuf definitions for gRPC services.
- Common Kafka event DTOs.

### Security Core

Security Core defines all security-related functionality used across services. This includes:

#### JWT Management

This is implemented via a `SecurityAutoConfiguration` class that each service imports to its own security configuration to setup JWT filtering.
> [!NOTE]
> The auto configuration depends on the PublicKeyProvider interface being implemented in order to setup JWT authentication.

#### JWT Failure Handling

This is implemented via a `JwtAuthenticationEntryPoint` class that handles authentication failures globally across services.

#### Public Key Provider

The `PublicKeyProvider` interface that each service implements, allows the service to fetch the public key that is used to validate incoming JWT tokens via the auth service.
