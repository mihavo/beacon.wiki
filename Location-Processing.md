<p>
Location processing consists of 4 independent flows:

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

1. Each record is sent to a Redis stream data structure (similar to a log, allowing however for deletions).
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
> To avoid race conditions, in case multiple location publish requests run eviction simultaneously we use a concurrent hash map of userIds & Webflux Mono reactive publishers to assign a single eviction process per userId.

Each eviction process reads the size of the location records stream for the userId and if it exceeds the threshold, it performs a trim operation. The trim operation works as follows:

- We select a chunk of the oldest records to trim (i.e. send over to the history service for persistence and delete afterwards). The chunk size is calculated from a predefined, configurable ratio (percentage) of the stream size. The default size is set to 0.4 (40% of the stream).
- For the selected chunk of records, we find the location records that are closest to each other in distance and we keep
  the average of their coordinates while keeping the most recent timestamp.

   > The merge operation happens with sets of pairs of location records. Merging is primarily done to reduce duplication of locations that are very close to each other.

- The processed records are sent via a Kafka topic to the history service for long-term storage. A timeout is set on the
   send operation to avoid blocking the eviction process indefinitely in case of issues with Kafka. In case of timeout or failure, the eviction process logs the error and aborts without deleting any records. This ensures that no data is lost, while the eviction can be retried with the next batch.
- Finally, the processed records are deleted from the location records stream.

> [!NOTE]
> The eviction process is the only way via which location records are persisted to the history service. This means that if a user stops publishing locations before reaching the eviction threshold, their location records are only store in cache and not persisted long-term.

## Location Streaming

<div align="center">
<img src="https://raw.githubusercontent.com/mihavo/beacon/refs/heads/main/assets/location_streaming_flow.png" width="900px">
</div>

<br/>

The location streaming flow is responsible for delivering real-time location updates to connected clients. As shown in the diagram above:

- Mobile clients establish SSE connections to the location service to receive real-time location updates **for a specified user that is connected with**
- After authentication, the service evaluates if the requested user is in the authenticated user's connections list.
 To achieve this, the location service has a cached copy of each user's connections list, which is updated via Kafka events published by the user service whenever a connection is added or removed.
- If the requested user is in the connections list, the service uses a Spring Data `StreamReceiver`  to retrieve a continueous stream of location events from the Kafka topic where the location publishing flow publishes the last known location events for the specified user.
- The location records are then sent to the connected client via the SSE connection.

A client's requests for location streaming of a new connection might fail until the location service receives the added connection event from the user service.

> [!TIP]
For multiple connection location retrievals, the bounding box queries via the map service are more efficient. See [Bounding Box Queries](Location-Processing.md#bounding-box-queries).
