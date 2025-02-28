# Database
Task Table
- log_id: Primary key
- worker_id: Worker doing task (references User)
- product_id: Product to be made (references Product)
- activity: Activity type
- input_weight: Weight of input in kg
- output_weight: Weight of output in kg
- loss_weight: Weight of loss in kg
- status: Completion Status specified as progressing/paused/done
- start_date: Start Date
- start_time: Start Time
- end_date: End Date
- end_time: End Time
- notes: Notes made

Product Table
- product_id: Primary key
- category: Flour/Cookies/Beans/Coffee Substitute
- name: Product Name
# API
`GET /api/tasks`\
Get data on tasks\
**Query String Params**
| Field | Description |
|-|-|
| product | filter by product id |
| worker | filter by worker id |
| since | filter by start dates at or after since |
| until | filter by end dates at or before until |

`GET /api/tasks/{id}`\
Get specific task data

`POST /api/tasks`\
Create task

`PUT /api/tasks/{id}`\
Update specific task

`GET /api/products`\
Get all product data

`GET /api/products/{id}`\
Get specific product data