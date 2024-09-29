
---

#### **View Approved Requests**


This endpoint allows a householder to view all their approved service requests.

- **Endpoint**: `GET /api/user/services/approved`

- **Description**: View all approved service requests for the householder and service provider.

- **Authentication**: Requires Bearer token.

```curl
curl -X GET "http://localhost:8080/api/user/services/approved" \
-H "Authorization: Bearer <token>"
```

### Response

```json
{
  "status": "Success",
  "message": "Approved requests fetched successfully",
  "data": [
    {
      "request_id": "1255",
      "service_id": "1950",
      "requested_time": "2024-09-22T12:49:02Z",
      "scheduled_time": "2024-09-23T15:40:00Z",
      "status": "Approved",
      "approve_status": true
    }
  ]
}
```
