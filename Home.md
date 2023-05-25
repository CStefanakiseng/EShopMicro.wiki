Welcome to the **EShopMicro** wiki!

**EShopMicro** is a sample solution to demonstrate the implementation of a microservices architectured system based on best practices and SOLID principles. 

EShopMicro simulates the main functionalities of an eShop utilizing a wide range of technologies. It is built using **ASP.NET Core Web API** applications, **Docker** for containerization and orchestration, **gRPC** and **RabbitMQ** for the microservices intercommunication, **Ocelot API Gateway** for the gateway/aggregation layer, different database platforms like **NoSQL(MongoDB, Redis)** and **Relational databases(PostgreSQL, SqlServer)**, **Dapper** and **Entity Framework Core** as ORM Tools and is based on best practices **CQRS** with **Clean Architecture** implementation.

The big picture of the final architecture is as following:


![architecture](https://github.com/CStefanakiseng/EShopMicro/assets/15789797/d0b7d109-edbf-41fd-ab9f-ef37387f1b6d)

The system consists of the following components:

[Catalog Microservice](Catalog Microservice)

[Catalog Microservice](Catalog Microservice) 
which includes:
* ASP.NET Core Web API application
* REST API principles, CRUD operations
* Connection with a dockerized instance of **MongoDB NoSQL database** 
* N-Layer implementation using Repository Pattern
* Swagger Open API implementation
* Dockerfile and docker-compose implementation

### Basket microservice which includes:
* ASP.NET Core Web API application
* REST API principles, CRUD operations
* Connection with a dockerized instance of **Redis database**
* **Consuming Discount Grpc Service** for inter-service sync communication to calculate product final price
* **Publishing BasketCheckout Queue** using **MassTransit** and **RabbitMQ**
* Swagger Open API implementation
* Dockerfile and docker-compose implementation

### Discount microservice which includes:
* ASP.NET Grpc Server application
* Building a Highly Performant inter-service gRPC communication with Basket Microservice
* Exposing Grpc Services by creating Protobuf messages
* Using Dapper for micro-orm implementation to simplify data access and ensure high performance
* Connection with a dockerized instance of PostgreSQL database
* Dockerfile and docker-compose implementation

<u>**_Microservices Communication_**</u>
* Sync inter-service gRPC Communication
* Async Microservices Communication using RabbitMQ Message-Broker Service
* Using RabbitMQ Publish/Subscribe Topic Exchange Model
* Using MassTransit for abstraction over RabbitMQ Message-Broker system
* Publishing BasketCheckout event queue from Basket microservices and Subscribing this event from Ordering microservices
* Create RabbitMQ EventBus.Messages Common Class Library and add references Microservices


### Ordering microservice which includes:
* ASP.NET Core Web API application
* Implementing **DDD, CQRS and Clean Architecture** using **Best Practices**
* Developing **CQRS** with using **MediatR, FluentValidation and AutoMapper** nuget packages
* **Consuming RabbitMQ BasketCheckout** event queue using **MassTransit-RabbitMQ Configuration**
* Connection with a dockerized instance of **SqlServer**
* Using **Entity Framework Core** ORM and auto migrate to SqlServer when application Startup
* Swagger Open API implementation
* Dockerfile and docker-compose implementation

###API Gateway Ocelot microservice which includes:
* Implement API Gateways with **Ocelot**
* Sample microservices/containers to **reroute through the API Gateways**
* Run multiple different **API Gateway/BFF** container types
* The **Gateway aggregation pattern** in Shopping.Aggregator
* Dockerfile and docker-compose implementation

###WebUI ShoppingApp microservice which includes:
* ASP.NET Core Web Application with Bootstrap 4 and Razor template
* Call Ocelot APIs with HttpClientFactory and Polly
* Aspnet core razor tools — View Components, partial Views, Tag Helpers, Model Bindings and Validations, Razor Sections etc..
* Dockerfile and docker-compose implementation

###Microservices Cross-Cutting Implementations
* Implementing **Centralized Distributed Logging with Elastic Stack (ELK); Elasticsearch, Logstash, Kibana** and **SeriLog** for Microservices
* Use the **HealthChecks** feature in back-end ASP.NET microservices
* Using **Watchdog** in separate service that can watch health and load across services, and report health about the microservices by querying with the 
  **HealthChecks**

###Microservices Resilience Implementations
* Making Microservices more **resilient** Use **IHttpClientFactory** to implement resilient **HTTP requests**
* Implement **Retry** and **Circuit Breaker patterns** with exponential backoff with **IHttpClientFactory** and **Polly** policies

###Ancillary Containers
* Use **Portainer** for Container lightweight management UI which allows you to easily manage your different Docker environments
* **pgAdmin PostgreSQL** Tools feature rich Open Source administration and development platform for PostgreSQL

##Docker Compose establishment with all microservices on docker;
* Containerization of microservices
* Containerization of databases
* Override Environment variables