
---

#### **View Bookings**


This endpoint allows a householder to view all their service bookings.

- **Endpoint**: `GET /api/user/bookings`

- **Description**: View all service bookings made by the householder.

- **Authentication**: Requires Bearer token.

```curl
curl -X GET "http://localhost:8080/api/user/bookings" \
-H "Authorization: Bearer <token>"

```
### Success Response

```json
{
  "status": "Success",
  "message": "Service Request fetched successfully",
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
  "error_code":1003,
  "message": "Failed to fetch service requests"
}

```