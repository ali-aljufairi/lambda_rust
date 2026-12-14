# Pizza lookup with AWS Lambda and Rust

The [HTTP handler](src/main.rs) looks up a pizza by its `pizza_name` path parameter. The tests cover a valid name, a missing parameter, and an unknown pizza.

## Run the tests

With Rust and Cargo installed, run `cargo test` from the repository root. The tests use mock requests and do not require an AWS deployment.

See [serverless.yaml](serverless.yaml) for the deployment configuration.
