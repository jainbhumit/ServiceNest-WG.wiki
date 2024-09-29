# Sign Up API

This endpoint allows a new user to sign up as a householder, service provider, or admin.

- **Endpoint**: `POST /signup`

- **Description**: Sign up a new user.

```curl
curl -X POST "http://localhost:8080/signup" \
-H "Content-Type: application/json" \
-d '{"name": "John Doe", "email": "johndoe@gmail.com", "password": "password", "role": "Householder", "address": "123 Main St", "contact": "1234567891"}'
```

### Request Body

```json
{
  "name": "John Doe",
  "email": "johndoe@gmail.com",
  "password": "password",
  "role": "Householder",
  "address": "123 Main St",
  "contact": "1234567891"
}
```
### Sucess Response
```json
{
  "status": "Success",
  "message": "User created successfully"
}
```

### Error Response
```json
{
  "status": "Fail",
  "error_code":1001
  "message": "Invalid request body"
}
```
```json
{
  "status": "Fail",
  "error_code":1009,
  "message": "User already exists"
}
```
```json
{
  "status": "Fail",
  "error_code":1006,
  "message": "Error creating user"
}
```

