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
- start_timestamp: Start Date and time
- end_timestamp: End Date and Time
- notes: Notes made
# API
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