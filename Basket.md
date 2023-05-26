### Basket REST API
| **Verb** | **Request URI**                               | **Use Case**                                       |
|----------|-----------------------------------------------|----------------------------------------------------|
| GET      | api/v1/Basket                                 | Get Basket and Items by username                   |
| POST     | api/v1/Basket                                 | Update Basket and Items (add-remove item in basket)|
| DELETE   | api/v1/Basket/{id}                            | Delete Basket                                      |
| POST     | api/v1/Basket/Checkout                        | Checkout Basket                                    |