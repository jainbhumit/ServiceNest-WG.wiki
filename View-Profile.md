
---

### **User Endpoints**

#### **View Profile**

This endpoint allows the user to fetch their profile information.

- **Endpoint**: `GET /api/user/profile`

- **Description**: Fetch the current user's profile information.

- **Authentication**: Requires Bearer token.

```curl
curl -X GET "http://localhost:8080/api/user/profile" \
-H "Authorization: Bearer <token>"

```
### Sucess Response

```json
{
  "status": "Success",
  "message": "User profile fetched successfully",
  "data": {
    "id": "user-id",
    "name": "John Doe",
    "email": "johndoe@gmail.com",
    "password":"hashed password",
    "role": "Householder",
    "address": "123 Main St",
    "contact": "1234567891"
  }
}
```

### Error Response
```json
{
  "status": "Fail",
  "error_code":1008,
  "message": "error viewing user"
}

```
