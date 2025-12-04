## Map Streaming Flow

<div align="center">
<img src="https://raw.githubusercontent.com/mihavo/beacon/refs/heads/main/assets/map-streaming-flow.png" width="900px">
</div>

<br/>

>[!NOTE]
> The diagram above illustrates the map streaming flow. You can check it out [here](https://excalidraw.com/#json=ExYdJ-5C7OyNBamWzFIpt,5aYtVgfX81_aS4pjSz0Uzw)

The map streaming workflow consists of 2 separate continuous flows:

- The inbound location events of the users that act as producers of location data
- The outbound map tiles that are streamed to the users as consumers of map data

### Inbound Location Events Flow

1. The location service [consumes batched location events](https://github.com/mihavo/beacon/wiki/Location-Processing) from mobile clients and pushes them to a Kafka topic.
2. The map streaming service declares a consumer group that listens to the location events topic and routes them to the
`Event Router`.

### Outbound Map Tiles Flow (Bounding Box Queries)

1. A mobile client sends a bounding box query to the map service, requesting locations of all connected users for a specific area (defined by the bounding box coordinates min/max longitude/latitude).
2. The map constructs a bounding box object from the query parameters and uses the `Event Router` to create a `Subscription` object that assigns the currently authenticated user's ID as the client ID and the bounding box as the area of interest.
3. Any new location events will be streamed to the client via the subscription and streamed back to the client as
   Server-Sent Events (SSE).

## Event Router

The Event Router is the core component of the map streaming service. It is responsible for managing subscriptions and routing location events to the appropriate subscribers based on their areas of interest. There are two main flows
within the Event Router: handling incoming location events and managing subscriptions for outbound map tiles.

### Handling Subscriptions

1. The map service requests the Event Router to create a new subscription when a client sends a bounding box query.
2. The Event Router creates a `Subscription` object that includes the user ID, the bounding box and a [Sink](https://projectreactor.io/docs/core/release/reference/coreFeatures/sinks.html) that acts as a publisher of location events.
3. The new subscription object is added to a thread-safe map of user IDs and active subscriptions.
4. The subscription together with an [Envelope](https://locationtech.github.io/jts/javadoc/org/locationtech/jts/geom/Envelope.html) containing the bounding box coordinates is added to a Quad Tree for efficient spatial querying later.
5. The Event Router returns the Sink to the map service, which uses it to stream location events back to the client.

### Handling Incoming Location Events

1. The map service notfies the Event Router of new location events received from the location service.
2. The Event Router uses its Quad Tree to query all subscriptions' envelopes (i.e. bounding box coordinates) that
contain the event's coordinates
3. For each matching subscription, the event's coordinates are validated against the subscription's bounding box to ensure it falls within the area of interest.
4. If the event is within the bounding box, we check with the friends service (a spring service that maintains a list of friends for each user in cache similarly to the location service) whether the subscription's user ID is connected to the event's user ID.
  Essentially, since the events are received for all users, we need to validate that the subscriber is allowed to see the event.
5. If the check passes, the event is pushed to the subscription's Sink, which pushes it back to the client.
