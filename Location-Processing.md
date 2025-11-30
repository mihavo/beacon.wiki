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
<img src="https://raw.githubusercontent.com/mihavo/beacon/refs/heads/main/assets/location_publish_flow.png" alt="Location Publish Flow" width="900px">
</div>

<br/>

Users publish their real-time location updates to the Location Service via gRPC.
