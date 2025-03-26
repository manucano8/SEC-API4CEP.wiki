This manual provides a detailed guide on how to use SEC-API4CEP and the operations it offers, and provides an overview of how to interact with the API through the Swagger user interface for a more intuitive and efficient user experience.

## Introduction
SEC-API4CEP is a RESTful API which permits the definition and storage of event types and patterns, their deployment in a CEP engine, and the update and removal of those previously deployed in the engine both at design and execution time.

ystem users can execute several operations in the system, which are explained in the following section, as well as it is explained how they can be invoked though Swagger User Interface.


## Operations provided by SEC-API4CEP
SEC-API4CEP offers a wide range of operations, which we have classified according to the entity they manage.

We will first discuss the operations used to handle event types, then those that handle event patterns, and finally those that handle API users.

### Operations over Event Types

* GET /event-type:
* GET /event-type/{id}:
* GET /event-type/{name}:
* POST /event-type:
* DELETE /event-type/{id}:
* PUT /event-type/{id}:
* PUT /event-type/ready/{id}:
* PUT /event-type/unready/{id}:
* PUT /event-type/deploy/{id}:
* PUT /event-type/undeploy/{id}:


### Operations over Event Patterns

* GET /event-pattern:
* GET /event-pattern/{id}:
* GET /event-pattern/{name}:
* POST /event-pattern:
* DELETE /event-pattern/{id}:
* PUT /event-pattern/{id}:
* PUT /event-pattern/ready/{id}:
* PUT /event-pattern/unready/{id}:
* PUT /event-pattern/deploy/{id}:
* PUT /event-pattern/undeploy/{id}:

### Operations over Users
* POST /user/create:
* GET /user/getAll:
* GET /user/getById/{id}:
* PUT /user/update/{id}:
* DELETE /user/delete/{id}:
* POST /user/authenticate:

## How to use SEC-API4CEP Swagger UI
Swagger UI presents an interface (Figure 1) that not only acts as API documentation, but also allows the user to make use of the APIs operations. These operations handle the direct interaction between the API, the MySQL database responsible for storing the event types and patterns, and the CEP-based application.

System users can invoke all the operations through the user interface displayed in the path: [https://localhost:443](https://localhost:443).

### Create a new user
### Authenticate
### Obtain every event type
### Create a new event pattern
### Deploy an event pattern
### Update a previously deployed event pattern
