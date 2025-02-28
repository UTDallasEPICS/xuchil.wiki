# Database
Inventory Table
- product_id: Product counted (references Product), doubles as Primary key
- quantity: Quantity of product available in kg
- threshold: Threshold which product quantity should be kept above
# API
`GET /api/inventory`\
Get all inventory data

`GET /api/inventory/{id}`\
Get specific inventory data

`POST /api/inventory`
Create inventory item

`PUT /api/inventory/{id}`\
Update specific inventory item