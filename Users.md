# Database
User Table
- user_id: Primary Key
- username: Username
- password: Hashed Password
- role: Worker/Admin
- email: User Email
- phoneno: User Phoneno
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
