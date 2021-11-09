This project implements 3 different layers of testing: Unitest, Integration, and Ui


## Integration Tests

Integration tests are applied to `Stores` [See architecture -Store](missing link). These tests validate the behavior of stores with _all_ the real dependencies that they implement, only the most outer boundaries are mocked ( remote calls with mockwebserver,  or OS-specific features 