# View Service Requests API

This endpoint allows a service provider to view all service requests.

- **Endpoint**: `GET /api/provider/requests`

- **Description**: View all service requests for the provider.

- **Authentication**: Requires Bearer token.

```curl
curl -X GET "http://localhost:8080/api/provider/requests" \
-H "Authorization: Bearer <token>"
```
### Response

```json
{
  "status": "Success",
  "message": "Service requests fetched successfully",
  "data": [
    {
      "request_id": "1255",
      "service_id": "1950",
      "requested_time": "2024-09-22T12:49:02Z",
      "scheduled_time": "2024-09-23T15:40:00Z",
      "status": "Pending",
      "approve_status": false
    }
  ]
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1006,
  "message": "error fetching request"
}

```