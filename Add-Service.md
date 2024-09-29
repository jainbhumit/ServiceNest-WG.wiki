
---

#### **Add Service**

This endpoint allows a service provider to add a new service.

- **Endpoint**: `POST /api/provider/services`

- **Description**: Add a new service to the provider’s list.

- **Authentication**: Requires Bearer token.

```curl
curl -X POST "http://localhost:8080/api/provider/services" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d '{"name": "Carpentry", "description": "Woodworking and carpentry services", "price": 500, "category": "Maintenance"}'
```
### Request Body

```json
{
  "name": "Carpentry",
  "description": "Woodworking and carpentry services",
  "price": 500,
  "category": "Maintenance"
}
```
### Success Response

```json
{
  "status": "Success",
  "message": "Service added successfully",
  "data": {
    "service_id": "1950"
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