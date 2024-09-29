
---

#### **View Service Reports**


This endpoint allows the admin to view reports for services requests.

- **Endpoint**: `GET /api/admin/reports`

- **Description**: Fetches service request reports, including completed, pending, and canceled requests.

- **Authentication**: Requires Bearer token.

```curl
curl --location 'http://localhost:8080/api/admin/reports?limit=1&offset=0' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6Ikp...'
```
### Success Response

```json
{
    "status": "Success",
    "message": "Reports fetched successfully",
    "data": [
        {
            "id": "1255",
            "householder_id": "c195c6c5-db79-426c-b865-5ade195998b0",
            "householder_name": "faraz",
            "householder_address": "noida colony",
            "service_name": "",
            "service_id": "1950",
            "requested_time": "2024-09-22T12:49:02Z",
            "scheduled_time": "2024-09-23T15:40:00Z",
            "status": "Pending",
            "approve_status": false
        },
]
}
```
### Error Response
```json
{
    "status": "Fail",
    "error_code":1006,
    "message": "Error generating reports"

}
```