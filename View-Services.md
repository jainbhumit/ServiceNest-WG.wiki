
---

#### **View Services**

This endpoint allows a service provider to view all the services they have listed.

- **Endpoint**: `GET /api/provider/services`

- **Description**: Fetches a list of services offered by the provider.

- **Authentication**: Requires Bearer token.

```curl
curl -X GET "http://localhost:8080/api/provider/services" \
-H "Authorization: Bearer <token>"
```
### Success Response

```json
{
  "status": "Success",
  "message": "Services fetched successfully",
  "data": [
    {
      "service_id": "1950",
      "name": "Carpentry",
      "description": "Woodworking and carpentry services",
      "price": 500,
      "category": "Maintenance"
    },
    {
      "service_id": "1951",
      "name": "Plumbing",
      "description": "Fixing leaks and plumbing issues",
      "price": 400,
      "category": "Repair"
    }
  ]
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1006,
  "message": "Error fetching services"
}

```
