
#### **Update Profile**

This endpoint allows users to update their profile information.

- **Endpoint**: `PUT /api/user/profile`

- **Description**: Update the current user's profile information.

- **Authentication**: Requires Bearer token.

```curl
curl -X PUT "http://localhost:8080/api/user/profile" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d '{"email": "newemail@gmail.com", "password": "newpassword", "address": "456 Another St", "contact": "9876543210"}'

```
### Request Body

```json
{
  "email": "newemail@gmail.com",
  "password": "newpassword",
  "address": "456 Another St",
  "contact": "9876543210"
}
```
### Success Response
```json
{
  "status": "Success",
  "message": "User updated successfully"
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
  "error_code":1006,
  "message": "Error updating user"
}

```
