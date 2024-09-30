
---

#### **Update Service Request**


This endpoint allows a householder to update an existing service request.

- **Endpoint**: `PUT /api/user/services/request`

- **Description**: Update an existing service request.

- **Authentication**: Requires Bearer token.

```curl
curl -X PUT "http://localhost:8080/api/user/services/request" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d '{"id": "6053", "scheduled_time": "2024-09-23 17:00"}'

```

### Request Body

```json
{
  "id": "6053",
  "scheduled_time": "2024-09-23 17:00"
}
```
### Success Response
```json
{
  "status": "Success",
  "message": "service request has been successfully rescheduled"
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
  "error_code":2001,
  "message": "user ID is required"
}

```