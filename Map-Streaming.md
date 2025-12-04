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
Event Router.

### Outbound Map Tiles Flow (Bounding Box Queries)

1. A mobile client sends a bounding box query to the map service, requesting locations of all connected users for a specific area (defined by the bounding box coordinates min/max longitude/latitude).
2. The map constructs a bounding box object from the query parameters and creates a `Subscription` object that assigns the currently authenticated user's ID as the client ID and the bounding box as the area of interest. As part of the `Subscription` we also create a `Reactor Sink` that will be used to push location updates to the client in real-time.
