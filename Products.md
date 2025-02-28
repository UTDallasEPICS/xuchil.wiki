# Database
Product Table
- product_id: primary key
- category: flour/cookies/beans/coffee substitute
- name: product name
- is_end_product: whether the product is an end product or raw material/intermediate product

# API
`GET /api/products`\
Get all product data

`GET /api/products/{id}`\
Get specific product data