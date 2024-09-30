# Login API

This endpoint allows a user to log in and get a token for future requests.

- **Endpoint**: `POST /login`
- **Description**: User login to obtain an authentication token.

```curl
curl -X POST "http://localhost:8080/login" \
-H "Content-Type: application/json" \
-d '{"email": "useremail@gmail.com", "password": "password"}'

```
### Request Body

```json
{
  "email": "useremail@gmail.com",
  "password": "password"
}
```
### Sucess Response
```json
{
  "status": "Success",
  "message": "Token generated successfully",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1001,
  "message": "Invalid request body"
}

```
```json

{
  "status": "Fail",
  "error_code":1005,
  "message": "Invalid email or password"
}

```
```json

{
  "status": "Fail",
  "error_code":1006,
  "message": "Error generating token"
}

```