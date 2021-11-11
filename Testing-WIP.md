This project implements 3 different layers of testing: Unitest, Integration, and Ui


## Integration Tests

Integration tests are applied to `Stores` [See architecture -Store](missing link). These tests validate the behavior of stores with _all_ the real dependencies that they implement. Only the most outer boundaries are mocked ( remote calls with mock-webserver,  or OS-specific features i.e location provider, sensor, etc)

At the time of writing Hilt does not support vanilla JVM testing. So Robolectric was chosen for fast cheap integration tests. 

Integration tests reside on the `app` module. This was decided because:
* We don't couple feature modules just to build the DI graph.
* The app module is the module that bundles all the dependencies thus is the best place to build test environments as close as production as possible with minimum maintenance.