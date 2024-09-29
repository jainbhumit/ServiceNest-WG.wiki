
---

#### **Cancel Service Request**

This endpoint allows a householder to cancel a service request.

- **Endpoint**: `PATCH /api/user/services/request/{request_id}`

- **Description**: Cancel an existing service request.

- **Authentication**: Requires Bearer token.

```curl
curl -X PATCH "http://localhost:8080/api/user/services/request/6053" \
-H "Authorization: Bearer <token>"

```

### Path Parameters

- `request_id` (string) - The ID of the service request to be canceled.

### Success Response

```json
{
  "status": "Success",
  "message": "Request cancelled successfully"
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1006,
  "message": "Internal Server Error"
}

```
```json

{
  "status": "Fail",
  "error_code":2002,
  "message": "Missing request Id in params"
}

```