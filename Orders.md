# Database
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
# API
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