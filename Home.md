## What is NAME?
In a micro-services environment, one service may be dependent on tens of other dependencies with multiple versions. NAME is a library that helps you manage, expose and take decisions based on the state/version of your dependencies, by adding logic to fetch the state of yours and third-party dependencies. NAME does this by adding an endpoint to your application that exposes the service version and corresponding service dependencies state.

## What is NAME for?
### 1) Developer friendly dependencies definition
Specify your dependencies in a developer friendly JSON format. Keep you existing connection settings, using built-in locators.

### 2) Deep dependencies checks
Realtime recursive dependencies health check, including minimum/maximum version checks.

Optionally abort the application startup if any dependency reports an unhealthy state.

### 3) Dependencies status exposure
Expose the current status of the dependencies through a manifest endpoint in a machine readable JSON format and human friendly table layout.

### 4) Optionally register your services in a central location
Optionally register all your services against a central registration service, with regular health checks and manifest snapshots using the established registration interface.

You can use our [existing Registry solution](https://github.com/nosinovacao/name-registry-api) for central registration.