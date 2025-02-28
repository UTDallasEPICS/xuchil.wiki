# Users
## Database
User Table
- user_id: primary key
- username: username
- password: hashed password
- role: worker/admin
- email: user email
- phoneno: user phone number
## API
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

# Products
## Database
Product Table
- product_id: primary key
- category: flour/cookies/beans/coffee substitute
- name: product name
- is_end_product: whether the product is an end product or raw material/intermediate product

## API
`GET /api/products`\
Get all product data

`GET /api/products/{id}`\
Get specific product data

# Tasks
## Database
Task Table
- log_id: primary key
- worker_id: worker doing task (references User)
- product_id: product to be made (references Product)
- activity: activity type
- input_weight: weight of input in kg
- output_weight: weight of output in kg
- loss_weight: weight of loss in kg
- status: progressing/paused/done
- start_timestamp: start date and time
- end_timestamp: end date and time
- notes: observations made
## API
`GET /api/tasks`\
Get all task data\
**Query String Params**
| Field | Description |
|-|-|
| product | filter by product id |
| worker | filter by worker id |
| since | filter by start timestamps at or after *since* |
| until | filter by end dates at or before *until* |

`GET /api/tasks/{id}`\
Get specific task data

`POST /api/tasks`\
Create task

`PUT /api/tasks/{id}`\
Update specific task

# Inventory
## Database
Inventory Table
- product_id: product counted (references Product), doubles as primary key
- quantity: quantity of product available in kg
- threshold: threshold which product quantity should be kept above
## API
`GET /api/inventory`\
Get all inventory data

`GET /api/inventory/{id}`\
Get specific inventory data

`POST /api/inventory`
Create inventory item

`PUT /api/inventory/{id}`\
Update specific inventory item

# Orders
## Database
Order Table
- order_id: primary key
- client: name of customer ordering products
- delivery_address: address to deliver to
- delivery_date: date to deliver on
- delivery_method: personal/mail
- delivery_status: pending/done

OrderedProduct Table
- order_id: order including product (references Order)
- product_id: product being ordered (references Product)
- quantity: quantity of product in order
## API
`GET /api/orders`\
Get all order data

`GET /api/orders/{id}`\
Get specific order data

`POST /api/orders`\
Create order

`PUT /api/orders/{id}`\
Update specific order

`GET /api/orders/{id}/products`\
Get products ordered within specific order

`POST /api/orders/{id}/products`\
Add product to specific order

`PUT /api/orders/{id}/products/{product_id}`\
Update specific product quantity of specific order

`DELETE /api/orders/{id}/products/{product_id}`\
Delete specific product quantity from specific order