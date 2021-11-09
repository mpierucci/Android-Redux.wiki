This project implements 3 different layers of testing: Unitest, Integration, and Ui


## Integration Tests

Integration tests are applied to `Stores` [See architecture -Store](missing link). These tests validate the behavior of stores with _all_ the real dependencies that they implement, only the most outer boundaries are mocked ( remote calls with mockwebserver,  or OS-specific features like sensors, location, etc).

These tests run on the JVM and are suited to be run in local workstations or over CI (Pr checks, etc). 

At the time of writing this, Hilt does not support vanilla JVM testing so the options for integration test were:

* Use Roboeletric to run Android unit test on the JVM ( This is the selected choice)
* Build the dependencies for the test manually which could incur a lot of replication and maintenance to mirror the production dependencies graph or coupling modules and expose unnecessary info from modules.