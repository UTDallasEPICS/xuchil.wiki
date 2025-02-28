# Database
User Table
- user_id: primary key
- username: username
- password: hashed password
- role: worker/admin
- email: user email
- phoneno: user phone number
# API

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
