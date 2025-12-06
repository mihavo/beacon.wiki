## Geofencing

Geofencing is used to create a radius-based area of interest around a specific geographic point (defined by latitude and longitude). Clients can subscribe to receive location updates for users related to that area. The events that will trigger
notifications for subscribed area are the following:

- A user enters the geofenced area
- A user is nearby (within a configurable distance) to the geofenced area

### Geofencing Flow

The geofencing flow consists of the following steps:

1. A mobile client sends a geofencing subscription request for a specific user id to the geofencing service, specifying the center point (latitude and longitude) and radius of the geofence, as well as the trigger point (ENTER or NEARBY).
2. The geofencing service creates a `Geofence` object that includes the user (owner) ID, target ID, center point, radius, trigger point.

---

3. The geofence service receives location events via a Kafka topic from the location service for all users.
4. For each location event we perform a PostGIS geospatial query to find all geofence subscriptions (ie `Geofence` objects) where:
   - The event's coordinates are within the geofence radius (for ENTER trigger point)
   - The event's coordinates are within a distance (set to 30 meters by default) from the geofence radius (for NEARBY trigger point)
5. For each matching geofence object we create a message notification event that is sent to a Kafka topic to be consumed by the notification service.
6. The notification service consumes the geofence notification events and sends a push notification via Firebase Cloud Messaging to the owner of the geofence.
