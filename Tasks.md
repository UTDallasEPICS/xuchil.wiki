# Database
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