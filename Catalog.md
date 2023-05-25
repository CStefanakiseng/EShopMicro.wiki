Catalog Microservice is implemented using Layered Architecture.

![catalog_architecture](https://github.com/CStefanakiseng/EShopMicro/assets/15789797/279c11bf-3360-488f-9c26-89138c81eb63)

<u>Service Layer:</u> The main interface of the business logic layer with the presentation layer. In this layer the Catalog API exists.

<u>Business Logic Layer:</u> The business rules are implemented here. This is the layer where the domain with all business rules exists.

<u>Data Access Layer:</u> Responsible for performing the CRUD operation to the database. Infrastructure layer that the repositories exist and which is responsible for the persistence of the business state.

### Catalog REST API
| **Verb** | **Request URI**                                | **Use Case**                     |
|----------|------------------------------------------------|----------------------------------|
| GET      | api/v1/Catalog                                 | List all products and categories |
| GET      | api/v1/Catalog/{id}                            | Get Product by productId         |
| GET      | api/v1/Catalog/GetProductByCategory/{category} | Get Products by category         |
| POST     | api/v1/Catalog                                 | Create new Product               |
| PUT      | api/v1/Catalog                                 | Update Product                   |
| DELETE   | api/v1/Catalog/{id}                            | Delete Product                   |