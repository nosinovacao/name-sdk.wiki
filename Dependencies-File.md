## Contents
1. [What is the dependencies file?](#what-is-dependencies-file)
2. [Format](#format)
3. [Example](#example)

## <a id="what-is-dependencies-file"></a> What is the dependencies file? 
The dependencies file is the place where the developer should declare the dependencies of the application, where to find the connection string and the minimum and maximum required versions of the dependencies.

By default the file is named _dependencies.json_ and is present at the root of the application. This file should contain all the dependencies of your application.

Even if a dependency is not using NAME yet consider declaring it in this file.

## Format

In its simplest form, the dependencies file has a root object with two properties, *infrastructure_dependencies* and *service_dependencies* of type array, these properties contain the [infrastructure dependencies](#infrastructure-dependency) and [services dependencies](#service-dependency) respectively.

### Infrastructure Dependency
An infrastructure dependency represents a third-party external service, that will not have NAME installed.
These dependencies have the following properties:

|Property Name|Allowed Values|Is Required|
|--- |--- |--- |
|type|<ul><li>OperatingSystem</li><li>MongoDb</li><li>RabbitMq</li><li>SqlServer</li></ul>|YES|
|min_version|<ul><li>*X*</li><li>*X.Y*</li><li>*X.Y.Z*</li></ul>|YES|
|max_version|<ul><li>X</li><li>*X.Y*</li><li>*X.Y.Z*</li><li>*</li></ul>|YES|
|name|A string|NO|
|connection_string|[See the connection_string chapter](#connection_string)|YES (except for the OperatingSystem type)|

#### OneOf Dependency
A OneOf dependency is a special kind allowed in Infrastructure dependencies. It is represented by a OneOf property of type array.

This dependency works as a conditional OR, which passes the checks if at least one the dependencies in it pass the check.

You can use it by putting dependencies inside its array.

#### OperatingSystem type

When the type of the dependency is **OperatingSystem** you must set the name of the expected OS in the property *os_name*, the allowed values are *Windows* and any Linux distribution. 

Also, you can use the following values for the *min_version* and *max_version*:

|Value                    |Correspondent Version|
|------------------------ |-------------------- |
|WindowsXP                |5.1                  |
|WindowsXPProfessionalx64 |5.2                  |
|WindowsServer2003        |5.2                  |
|WindowsServer2003R2      |5.2                  |
|WindowsVista             |6.0                  |
|WindowsServer2008        |6.0                  |
|WindowsServer2008R2      |6.1                  |
|Windows7                 |6.1                  |
|WindowsServer2012        |6.2                  |
|Windows8                 |6.2                  |
|WindowsServer2012R2      |6.3                  |
|Windows81                |6.3                  |
|WindowsServer2016        |10.0                 |
|Windows10                |10.0                 |

#### SqlServer type
|Value           |Correspondent Version|
|--------------- |-------------------- |
|SqlServer7      |7.0.623              |
|SqlServer2000   |8.0.384              |
|SqlServer2005   |9.0.1399             |
|SqlServer2008   |10.0.1600            |
|SqlServer2008R2 |10.50.1600           |
|SqlServer2012   |11.0.2100            |
|SqlServer2014   |12.0.2000            |
|SqlServer2016   |13.0.2186            |

### Service Dependency
A service dependency represents a service that has or will have NAME installed, with the manifest endpoint exposed.

These dependencies have the following properties:

|Property Name     |Allowed Values                                          |Is Required|
|----------------  |------------------------------------------------------- |---------- |
|min_version       |<ul><li>X</li><li>*X.Y*</li><li>*X.Y.Z*</li></ul>           |YES        |
|max_version       |<ul><li>X</li><li>*X.Y*</li><li>*X.Y.Z*</li><li>*</li></ul> |YES        |
|name              |A string                                                |YES        |
|connection_string |[See the connection_string chapter](#connection_string) |YES        |

### connection_string
This property, present in all dependencies which require a connection string is more versatile than the other properties and can be configured in one of the following ways:

#### Object with a locator property 
A locator is a mechanism created to get a connection string from a specified resource.

Using a locator to get the connection string, allows you to keep the connection string where you previously had it, without making any changes to the initial code base.

The possible locators and required properties can be checked in the table below.
<table>
    <tbody>
        <tr>
        <th>Locator Name</th>
        <th>Required Properties</th>
        <th colspan="1">Properties Description</th>
        <th>Supported Platforms</th>
        <th colspan="1">Description</th>
        </tr>
        <tr>
        <td colspan="1">ConnectionStrings</td>
        <td colspan="1">
            <p>key</p>
        </td>
        <td colspan="1">Key of the connection string</td>
        <td colspan="1">.Net 4.5+</td>
        <td colspan="1">Gets the connection string from the <em>ConfigurationManager.ConnectionStrings</em> collection.</td>
        </tr>
        <tr>
        <td rowspan="2">VSSettingsFile</td>
        <td>section</td>
        <td colspan="1">Section of the settings file in the Web.Config file</td>
        <td rowspan="2">.Net 4.5+</td>
        <td rowspan="2">Gets the connection string from a Visual Studio generated settings file.</td>
        </tr>
        <tr>
        <td colspan="1">key</td>
        <td colspan="1">Name of the setting</td>
        </tr>
        <tr>
        <td>AppSettings</td>
        <td>key</td>
        <td colspan="1">key of the connection string</td>
        <td>.Net 4.5+</td>
        <td colspan="1">Gets the connection string from the <em>ConfigurationManager.AppSettings</em> collection.</td>
        </tr>
        <tr>
        <td rowspan="2">JSONPath</td>
        <td>file</td>
        <td colspan="1">JSON file where the connection string is.</td>
        <td rowspan="2">
            <p>.Net 4.5+</p>
            <p>.Net Core</p>
        </td>
        <td rowspan="2">Gets the connection string from a JSON file using a JSON Path expression.</td>
        </tr>
        <tr>
        <td colspan="1">expression</td>
        <td colspan="1">JSON Path expression.</td>
        </tr>
        <tr>
        <td rowspan="2">XPath</td>
        <td colspan="1">file</td>
        <td colspan="1">XML file where the connection string is</td>
        <td rowspan="2">
            <p>.Net 4.5+</p>
            <p>.Net Core</p>
        </td>
        <td rowspan="2">Gets the connection string from an XML file using an XPath expression.</td>
        </tr>
        <tr>
        <td colspan="1">expression</td>
        <td colspan="1">XPath expression.</td>
        </tr>
    </tbody>
</table>

#### Static string
The *connection_string* value can be a string with the connection string. This should only be used for testing purposes, using a locator is the preferred way to set the connection string.

## Example
```json
{
  "$schema": "http://herms.cloudapp.net/schemas/name.dependencies.v1.jschema",
  "infrastructure_dependencies": [
    {
      "oneOf": [
        {
          "os_name": "Ubuntu",
          "type": "OperatingSystem",
          "min_version": "16.04",
          "max_version": "14.04"
        },
        {
          "os_name": "Windows",
          "type": "OperatingSystem",
          "min_version": "WindowsServer2008R2",
          "max_version": "*"
        }
      ]
    },
    {
      "type": "MongoDb",
      "min_version": "2.4",
      "max_version": "3.2",
      "connection_string": {
        "locator": "ConnectionStrings",
        "key": "MongoDBConnectionString"
      }
    },
    {
      "type": "RabbitMq",
      "name": "rabbitmq",
      "min_version": "3.5.8",
      "max_version": "*",
      "connection_string": {
        "locator": "ConnectionStrings",
        "key": "RabbitConnectionString"
      }
    }
  ],
  "service_dependencies": [
    {
      "name": "Recommendations Engine",
      "min_version": "2.3.7",
      "max_version": "3.2",
      "connection_string": {
        "locator": "JSONPath",
        
      }
    },
    {
      "name": "KMS",
      "min_version": "1.1.0",
      "max_version": "1.1.0",
      "connection_string": {
        "locator": "VSSettingsFile",
        "section": "nPVR.Services.KMSManager.Properties.Settings",
        "key": "KMSv2_URL"
      }
    },
    {
      "name": "Catalog Manager",
      "min_version": "1",
      "max_version": "*",
      "connection_string": {
        "locator": "AppSettings",
        "key": "CatalogRESTEndpoint"
      }
    },
    {
      "name": "Test EndPoint",
      "min_version": "1",
      "max_version": "*",
      "connection_string": "http://ct-cloud-be1:8081/nPVR/manifest"
    }
  ]
}
```