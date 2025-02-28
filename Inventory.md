# Database
Inventory Table
- product_id: product counted (references Product), doubles as primary key
- quantity: quantity of product available in kg
- threshold: threshold which product quantity should be kept above
# API
`GET /api/inventory`\
Get all inventory data

`GET /api/inventory/{id}`\
Get specific inventory data

`POST /api/inventory`
Create inventory item

`PUT /api/inventory/{id}`\
Update specific inventory item