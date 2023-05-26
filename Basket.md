Basket Microservice is implemented using Layered Architecture.


![basket_architecture](https://github.com/CStefanakiseng/EShopMicro/assets/15789797/a6a6756c-8b08-4fcf-b45d-3deb177c629b)


<u>Service Layer:</u> The main interface of the business logic layer with the presentation layer. In this layer the Catalog API exists.

<u>Business Logic Layer:</u> The business rules are implemented here. This is the layer where the domain with all business rules exists.

<u>Data Access Layer:</u> Responsible for performing the CRUD operation to the database. Infrastructure layer that the repositories exist and which is responsible for the persistence of the business state.

### Basket REST API
| **Verb** | **Request URI**                               | **Use Case**                                       |
|----------|-----------------------------------------------|----------------------------------------------------|
| GET      | api/v1/Basket                                 | Get Basket and Items by username                   |
| POST     | api/v1/Basket                                 | Update Basket and Items (add-remove item in basket)|
| DELETE   | api/v1/Basket/{id}                            | Delete Basket                                      |
| POST     | api/v1/Basket/Checkout                        | Checkout Basket                                    |