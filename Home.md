Welcome to the **EShopMicro** wiki!

**EShopMicro** is a sample solution to demonstrate the implementation of a microservices architectured system based on best practices and SOLID principles. 

EShopMicro simulates the main functionalities of an eShop utilizing a wide range of technologies. It is built using **ASP.NET Core Web API** applications, **Docker** for containerization and orchestration, **gRPC** and **RabbitMQ** for the microservices intercommunication, **Ocelot API Gateway** for the gateway/aggregation layer, different database platforms like **NoSQL(MongoDB, Redis)** and **Relational databases(PostgreSQL, SqlServer)**, **Dapper** and **Entity Framework Core** as ORM Tools and is based on best practices **CQRS** with **Clean Architecture** implementation.

The big picture of the final architecture is as following:


![architecture](https://github.com/CStefanakiseng/EShopMicro/assets/15789797/d0b7d109-edbf-41fd-ab9f-ef37387f1b6d)

The system consists of the following components:

### Catalog microservice which includes:
* ASP.NET Core Web API application
* REST API principles, CRUD operations
* Connection with a dockerized instance of **MongoDB NoSQL database** 
* N-Layer implementation using Repository Pattern
* Swagger Open API implementation
* Dockerfile and docker-compose implementation

### Basket microservice which includes:
* ASP.NET Core Web API application
* REST API principles, CRUD operations
* Connection connection with a dockerized instance of **Redis database**
* **Consuming Discount Grpc Service** for inter-service sync communication to calculate product final price
* **Publishing BasketCheckout Queue** using **MassTransit** and **RabbitMQ**
* Swagger Open API implementation
* Dockerfile and docker-compose implementation

### Discount microservice which includes:
* ASP.NET Grpc Server application
* Build a Highly Performant inter-service gRPC Communication with Basket Microservice
* Exposing Grpc Services with creating Protobuf messages
* Using Dapper for micro-orm implementation to simplify data access and ensure high performance
* PostgreSQL database connection and containerization
* Dockerfile and docker-compose implementation

<u>**_Microservices Communication_**</u>
* Sync inter-service gRPC Communication
* Async Microservices Communication with RabbitMQ Message-Broker Service
* Using RabbitMQ Publish/Subscribe Topic Exchange Model
* Using MassTransit for abstraction over RabbitMQ Message-Broker system
* Publishing BasketCheckout event queue from Basket microservices and Subscribing this event from Ordering microservices
* Create RabbitMQ EventBus.Messages Common Class Library and add references Microservices






### Ordering microservice which includes:
* ASP.NET Core Web API application
* Implementing **DDD, CQRS and Clean Architecture** using **Best Practices**
* Developing **CQRS** with using **MediatR, FluentValidation and AutoMapper** nuget packages
* **Consuming RabbitMQ BasketCheckout** event queue using **MassTransit-RabbitMQ Configuration**
* SqlServer database connection and containerization
* Using Entity Framework Core ORM and auto migrate to SqlServer when application Startup
* Swagger Open API implementation
* Dockerfile and docker-compose implementation