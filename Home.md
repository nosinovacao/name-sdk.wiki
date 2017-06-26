## What is NAME?
With hundreds of services, each of them having tens of dependencies, managing and maintaining the tree of dependencies for an application is a cumbersome but necessary task. NAME is a library that helps you manage, expose and take decisions based on the state/version of your dependencies, by adding logic to fetch the state of yours and third-party dependencies. NAME does this by adding an endpoint to your application that exposes the service version and corresponding service dependencies state.

## What is NAME for?
#### 1) Developer friendly dependencies definition
Specify your dependencies in a developer friendly JSON format. Keep you existing connection settings, using built-in locators.

#### 2) Deep dependencies checks
Realtime recursive dependencies health check, including minimum/maximum version checks.

Optionally abort the application startup if any dependency reports an unhealthy state.

#### 3) Dependencies status exposure
Expose the current status of the dependencies through a manifest endpoint in a machine readable JSON format and human friendly table layout.

#### 4) Optionally register your services in a central location
Optionally register all your services against a central registration service, with regular health checks and manifest snapshots using the established registration interface.

You can use our [existing Registry solution](https://github.com/nosinovacao/name-registry-api) for central registration.

## What problem does NAME solve?
In a micro-services environment the main source of problems are your dependencies, even if you have control over each of them **you will sooner of later have issues with versions inconsistency**. 

With hundreds of services, each of them having tens of dependencies, managing and maintaining the tree of dependencies for a service may become a really long but important and necessary task, a mistake may result in a **service connecting to a dependency in an unsupported version.**

Problems like these usually manifest long after the deployment of services, diagnosing this kind of problems is not an easy task and may have an impact on your end-users.