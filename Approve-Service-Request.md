# Approve Service Request API

This endpoint allows a householder to approve a service request.

- **Endpoint**: `PATCH /api/user/services/request/{request_id}/approve`

- **Description**: Approve a service request from a service provider.

- **Authentication**: Requires Bearer token.

```curl
curl -X PUT "http://localhost:8080/api/user/services/request/6053/approve" \
-H "Authorization: Bearer <token>"
```
### Request
```json
{
  "request_id": "6053",
  "provider_id": "ab8ec7e7-...."
}
```

- `request_id` (string) - The ID of the service request to be approved.

### Response

```json
{
  "status": "Success",
  "message": "Service request approved successfully"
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
  "message": "Internal server error"
}

```