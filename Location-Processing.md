<p>
Location processing consists of 3 independent flows:

1. Real-time location publishing by users to the location service.
2. Location streaming from the location service to connected clients.
3. Historical location storage & analytics by the history service.
4. Bounding Box queries for a user's connections via the map service.
</p>

>[!NOTE]
> The diagrams below illustrate the data flows for each of these processes. You can check them out [here](https://excalidraw.com/#json=ExYdJ-5C7OyNBamWzFIpt,5aYtVgfX81_aS4pjSz0Uzw)

## Location Publishing

<div align="center">
<img src="https://raw.githubusercontent.com/mihavo/beacon/refs/heads/main/assets/location_publish_flow.png" width="900px">
</div>

<br/>

Authenticated users call the  REST endpoint exposed by the Location Service to publish their current location. The location events are sent from the client in batches as pairs of latitude/longitude coordinates with timestamps.

Each pair (location record) follows a cache-then-persist pattern. This is done deliberately to ensure low latency (since a database write every few seconds cannot scale) ) by prioritizing streaming over durability of the records. As the above
diagram shows:

1. Each records is sent to a Redis stream data structure (similar to a log).
2. The last known location (based on timestamp) is extracted from the batch.
3. The coordinates from the last known location are stored in a redis geospatial index for fast retrieval.
4. Since the geospatial index cannot store a pair of coordinates with timestamps, the last known location's
   timestamp is stored in a separate redis string data structure.
5. An event containing the userId, coordinates and timestamp of the last known location is published to a Kafka topic.
6. The service [evaluates eviction](#eviction-of-stale-location-records) of stale location records.

## Eviction of Stale Location Records

To ensure that the cache does not grow indefinitely, the location service evaluates after each location publish the stream of the location records and checks if the number of records has exceeded a predefined threshold (currently set
to 100 records).
> [!NOTE]
> To avoid race conditions, in case multiple location publish requests run eviction simultaneously we use a concurrent hash map of userIds & Webflux Mono reactive publisher to assign a single eviction process per userId.

Each eviction process reads the size of the location records stream for the userId and if it exceeds the threshold, it performs a trim operation. The trim operation works as follows:
