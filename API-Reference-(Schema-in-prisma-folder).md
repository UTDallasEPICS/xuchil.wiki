Find all database schemes under prisma/schema.prisma

# User
`GET /api/users`\
Get all user data

`GET /api/users/{id}`\
Get specific user data

`POST /api/users`\
Register new user

`PUT /api/users/{id}`\
Update data on specific user

`DELETE /api/users/{id}`\
Delete specific user

`POST /api/login`\
Login to application, JSON Web Token sent back.

# Product
`GET /api/products`\
Get all product data

`GET /api/products/{id}`\
Get specific product data

`POST /api/products`\
Create product

`PUT /api/products/{id}`\
Update data on specific product

`DELETE /api/products/{id}`\
Delete specific product

# Task
`GET /api/tasks`\
Get all task data\
**Query String Params**
| Field | Description |
|-|-|
| product | filter by product id |
| worker | filter by worker id |
| status | filter by status |
| since | filter out start timestamps before *since* |
| until | filter out end timestamps after *until* |

`GET /api/tasks/{id}`\
Get specific task data

`POST /api/tasks`\
Create task

`PUT /api/tasks/{id}`\
Update specific task

# Inventory
`GET /api/inventory`\
Get all inventory data

`GET /api/inventory/{id}`\
Get specific inventory data

`POST /api/inventory`\
Create inventory item

`PUT /api/inventory/{id}`\
Update specific inventory item

`DELTETE /api/inventory/{id}`\
Delete specific inventory item

# Order
`GET /api/orders`\
Get all order data\
**Query String Params**
| Field | Description |
|-|-|
| status | filter by delivery status |
| since | filter out delivery dates before *since* |
| until | filter out delivery dates after *until* |

`GET /api/orders/{id}`\
Get specific order data

`POST /api/orders`\
Create order

`PUT /api/orders/{id}`\
Update specific order

# ProductCategory
`GET /api/products/categories/`\
Get all category data

`GET /api/products/categories/{id}`\
Get specific category data

`POST /api/products/categories/`\
- Create category

`PUT /api/products/categories/{id}` \
Update specific cateogry

`DELETE /api/products/categories/{id}`\
Delete specific category

# ProcessStep
`GET /api/steps/`\
Get all step data

`GET /api/steps/{id}`\
Get specific step data

`POST /api/steps/`\
Create step

`PUT /api/steps/{id}`\
Update specific step

`DELETE /api/steps/{id}`\
Delete specific step