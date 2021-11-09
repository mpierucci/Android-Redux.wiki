This project implements 3 different layers of testing: Unitest, Integration, and Ui


## Integration Tests

Integration tests are applied to `Stores` [See architecture -Store](missing link). These tests validate the behavior of stores with all ( actually most) the real dependencies that they implement, only the most outer boundaries are mocked ( remote calls with mockwebserver,  or OS-specific features like sensors, location, etc). These tests run on the JVM and are suited to be run in local workstations or over CI (Pr checks, etc). 

At the time being, Hilt is 