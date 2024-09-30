---

### **Householder Endpoints**

#### **Get Available Services**

This endpoint allows a householder and admin to get all available services.

- **Endpoint**: `GET /api/user/services`

- **Description**: Get the services.

- **Authentication**: Requires Bearer token.

```curl
curl --location 'http://localhost:8080/api/user/services' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR....'
```
### Success Response
```json
{
  "status": "Success",
  "message": "Available services",
  "data": [
    {
      "id": "1068",
      "name": "maid",
      "description": "make delicious food",
      "price": 300,
      "provider_id": "provider-id",
      "category": "maid"
    }
  ]
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1006,
  "message": "Internal server error"
}

```
