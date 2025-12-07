## Performance Benchmarks

This page documents the performance characteristics of the Beacon backend under simulated real-world and high-load scenarios using [k6](https://k6.io).
The purpose of these tests is to evaluate system behavior at scale and validate that the architecture can handle production-level traffic with predictable latency and stability.

### Requirements

To run the performance benchmarks, ensure you have the following installed:

- k6: Check the [installation docs](https://grafana.com/docs/k6/latest/set-up/install-k6/) for instructions.
- Access to a running instance of the Beacon backend services.

### Benchmark Results

- [100 Existing Users Publishing Locations](https://michaelvol.grafana.net/public-dashboards/91121faf7e4e4657a8828a07f6048ad6)
- [500 New Users Registering & Publishing Locations](https://michaelvol.grafana.net/dashboard/snapshot/UzSe6FwMMT301nOu0CNdvSJl3BGTHAPH)

### Location Publishing

There are 2 main scenarios & k6 tests for testing the performance of location publishing:

- **Custom Existing Users**: [The test](https://github.com/mihavo/beacon/blob/main/location-service/src/test/load/locations_publish.js) reads from a predefined list of existing users in a csv file under the `location-service/src/test/load/data/creds.csv` path. The format of the csv file is as follows:

  ```csv
  userId,password
  user1,pswd1
  user2,pswd2
  ...
  ```

  In the setup phase of the test, each user from the csv file authenticates and retrieves a JWT token. During the test execution, each virtual user (VU) simulates a mobile client that publishes a batch oflocation updates every 2 seconds using the `/locations` REST endpoint.

  > [!TIP]
  > If you want to limit the number of users for testing, you can provide the USERS_LIMIT environment variable when running the test. For example, to limit to 100 users:
  >
  > ```bash
  > export USERS_LIMIT=100
  > k6 run location-service/src/test/load/locations_publish.js
  > ```

- **Generated Users**: [The test](https://github.com/mihavo/beacon/blob/main/location-service/src/test/load/publish_stress_workflow.js) generates users on the fly during the setup phase of the test. Each virtual user (VU) creates a new user account via the `/auth/register` endpoint and then simulates location publishing. The number of users can be controlled via the `vus` parameter in the k6 options.

---

### Map Streaming

The [location streaming test](https://github.com/mihavo/beacon/blob/main/location-service/src/test/load/map_stream_stress_workflow.js) simulates multiple users connecting to the map service to receive real-time location updates for their connections within a specified bounding box.
It can be used alongside the location publishing tests to assess an end-to-end scenario where users publish locations and simultaneously receive updates via the map service.

A `creds.csv` file inside the `data` folder with existing users is required for this test, similar to the location publishing test. Each virtual user (VU) authenticates and establishes an SSE connection to the map service to receive location updates for their connections within a bounding box. The bounding box coordinates can be provided via environment variables `MIN_LON`, `MIN_LAT`, `MAX_LON`, `MAX_LAT`. If not provided, default coordinates are used.
