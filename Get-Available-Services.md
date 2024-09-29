---

### **Householder Endpoints**

#### **Get Available Services**

This endpoint allows a householder and admin to get all available services.

- **Endpoint**: `GET /api/user/services`

- **Description**: Get the services.

- **Authentication**: Requires Bearer token.

```curl
curl --location 'http://localhost:8080/api/user/services' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRob3JpemVkIjp0cnVlLCJleHAiOjE3Mjc0NTM3MDQsInJvbGUiOiJIb3VzZWhvbGRlciIsInVzZXJfaWQiOiJjMTk1YzZjNS1kYjc5LTQyNmMtYjg2NS01YWRlMTk1OTk4YjAifQ.6vv1v8ToJiSnoM4Ic3UFGMx9EJPSfBXjggvzImrpf0Q'
```
### SuccessResponse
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
```json

{
  "status": "Fail",
  "error_code":1006,
  "message": "Internal server error"
}

```
