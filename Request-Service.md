
---

### **Householder Endpoints**

#### **Request a Service**

This endpoint allows a householder to request a service.

- **Endpoint**: `POST /api/user/services/request`

- **Description**: Request a new service.

- **Authentication**: Requires Bearer token.

```curl
curl -X POST "http://localhost:8080/api/user/services/request" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d '{"service_name": "Carpenter", "scheduled_time": "2024-09-23 15:40"}'

```

### Request Body

```json
{
  "service_name": "Carpenter",
  "scheduled_time": "2024-09-23 15:40"
}
```
### Success Response
```json
{
  "status": "Success",
  "message": "Service request created successfully",
  "data": {
    "request_id": "6053"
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
  "error_code":1006,
  "message": "error requesting service"
}

```
For Admin 
```json

{
  "status": "Fail",
  "error_code":2001,
  "message": "user ID required"
}

```