## What is NAME?
With hundreds of services, each of them having tens of dependencies, managing and maintaining the tree of dependencies for an application is a cumbersome but necessary task. NAME is a library that helps you manage, expose and take decisions based on the state/version of your dependencies, by adding logic to fetch the state of yours and third-party dependencies. NAME does this by adding an endpoint to your application that exposes the service version and corresponding service dependencies state.

## What is NAME for?
* Assisting in dependencies management.
* Help avoiding cascading dependencies problems.
* Expose useful service information.
* Expose dependencies state.
* Encourage developer participation in infrastructure definition.

## What problem does NAME solve?
In a micro-services environment the main source of problems are your dependencies, even if you have control over each of them **you will sooner of later have issues with versions inconsistency**. 

With hundreds of services, each of them having tens of dependencies, managing and maintaining the tree of dependencies for a service may become a really long but important and necessary task, a mistake may result in a **service connecting to a dependency with an unsupported version.**

Problems like these usually manifest long after the deployment of services, diagnosing this kind of problems is not an easy task and may have an impact on your end-users. 

That's were NAME comes in, by having NAME installed since day one you will have an endpoint for debugging dependencies issues, logs for when dependencies do not meet the requirements and, optionally, you can register all your services in a central location, all this with minimal impact on your existent ecosystem.

## How does NAME accomplish its goals?
#### Providing a developer friendly dependencies definition
Specify your dependencies in a developer friendly JSON format. Keep you existing connection settings, using built-in locators.

#### Performing deep dependencies checks
Realtime recursive dependencies health check, including minimum/maximum version checks.

Optionally abort the application startup if any dependency reports an unhealthy state.

#### Exposing the dependencies status
Expose the current status of the dependencies through a **manifest**, provided via endpoints in machine readable JSON format and human friendly table layout.

#### Registering your services in a central location
Optionally register all your services against a central registration service, with regular health checks and manifest snapshots using the established registration interface. [Read more about it here.](Central-Registration)

#### Support for third-party dependencies
Support for state checks of third-party services without the need for specific drivers/software. Currently we support version and state resolution for the following third-party dependencies:
* SQL Server 7 and above.
* MongoDB.
* RabbitMQ.
* Windows.
* Linux.

## Example
The following example is based on a real world application, running with .Net 4.5 on IIS, with sensitive data removed and names changed.

The application is a micro-service API for handling orders in an online store, it runs only on Windows, needs MongoDB, needs RabbitMQ and has a dependency on the Users API.

#### Developer Configuration in `dependencies.json`:
```json
{
  "infrastructure_dependencies": [
    {
      "os_name": "Windows",
      "type": "OperatingSystem",
      "min_version": "WindowsServer2008R2",
      "max_version": "*"
    },
    {
      "type": "MongoDb",
      "min_version": "2.6",
      "max_version": "3.2",
      "connection_string": {
        "locator": "ConnectionStrings",
        "key": "Orders.Repository"
      }
    }
  ],
  "service_dependencies": [
    {
      "name": "Store Users API",
      "min_version": "3.3.0",
      "max_version": "*",
      "connection_string": {
        "locator": "AppSettings",
        "key": "UsersService-BaseUri"
      }
    }
  ]
}
```

#### Generated Manifest in `/manifest`
```json
{
  "nameVersion": "1.0.0",
  "name": "Store.Orders.API",
  "version": "1.3.0",
  "infrastructure_dependencies": [
    {
      "name": "Windows",
      "version": "6.3.9600",
      "min_version": "6.1.0",
      "max_version": "*"
    },
    {
      "name": "MongoDb",
      "version": "3.0.0",
      "min_version": "2.6.0",
      "max_version": "3.2.0",
      "value": "mongodb://mongo.internal:27017/StoreOrders?w=1"
    },
    {
      "name": "rabbitmq",
      "version": "3.6.5",
      "min_version": "3.0.0",
      "max_version": "3.6.5",
      "value": "amqp://app_orders:app_orders@rabbit.internal:5672/"
    }
  ],
  "service_dependencies": [
    {
      "name": "Store Users API",
      "version": "3.4.1",
      "min_version": "3.3.0",
      "max_version": "*",
      "infrastructure_dependencies": [
        {
          "name": "Windows",
          "version": "6.3.9600",
          "min_version": "6.1.0",
          "max_version": "*"
        },
        {
          "name": "MongoDb",
          "version": "3.0.0",
          "min_version": "2.4.0",
          "max_version": "3.0.0",
          "value": "mongodb://mongo.internal:27017/StoreUsers"
        }
      ],
      "service_dependencies": [],
      "value": "http://store.internal/users"
    }
  ]
}
```

#### Generated Table in `/manifest/ui`
![Example tabl from /manifest/ui](images/Example-Manifest-UI.png)