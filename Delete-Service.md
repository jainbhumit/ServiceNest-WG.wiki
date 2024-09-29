
---

#### **Remove Service**


This endpoint allows a service provider to remove an existing service.

- **Endpoint**: `DELETE /api/provider/services/{service_id}`

- **Description**: Remove a service from the provider’s list.

- **Authentication**: Requires Bearer token.

### Path Parameters

- `service_id` (string) - The ID of the service to be removed.

```curl
curl -X DELETE "http://localhost:8080/api/provider/services/1950" \
-H "Authorization: Bearer <token>"
```
### Success Response

```json
{
  "status": "Success",
  "message": "Service removed successfully"
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1008,
  "message": "Unexpected error"
}

```