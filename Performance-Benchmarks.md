## Performance Benchmarks

This page documents the performance characteristics of the Beacon backend under simulated real-world and high-load scenarios using [k6](https://k6.io).
The purpose of these tests is to evaluate system behavior at scale and validate that the architecture can handle production-level traffic with predictable latency and stability.

### Requirements

To run the performance benchmarks, ensure you have the following installed:

- k6: Check the [installation docs](https://grafana.com/docs/k6/latest/set-up/install-k6/) for instructions.
- Access to a running instance of the Beacon backend services.

### Location Publishing

There are 2 main scenarios & k6 tests for testing the performance of location publishing:

- **Custom Existing Users**: [The test](https://github.com/mihavo/beacon/blob/main/location-service/src/test/load/locations_publish.js) reads from a predefined list of existing users in a csv file under the `location-service/src/test/load/creds.csv` path. The format of the csv file is as follows:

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

- **Generated Users**: [The test](https://github.com/mihavo/beacon/blob/main/location-service/src/test/load/publish_stress_workflow.js) generates users on the fly during the setup phase of the test. Each virtual user (VU) creates a new user account via the `/auth/register` endpoint and then simulates location publishing. The number of users can be controlled via the `vus` parameter in the k6 options. The test considers a high-load scenario where each user publishes location updates every .1 seconds.

---
