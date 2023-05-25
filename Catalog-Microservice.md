### Catalog REST API
| **Verb** | **Request URI**                                | **Use Case**                     |
|----------|------------------------------------------------|----------------------------------|
| GET      | api/v1/Catalog                                 | List all products and categories |
| GET      | api/v1/Catalog/{id}                            | Get Product by productId         |
| GET      | api/v1/Catalog/GetProductByCategory/{category} | Get Products by category         |
| POST     | api/v1/Catalog                                 | Create new Product               |
| PUT      | api/v1/Catalog                                 | Update Product                   |
| DELETE   | api/v1/Catalog/{id}                            | Delete Product                   |