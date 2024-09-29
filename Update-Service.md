
---

#### **Update Service Request Status**

This endpoint allows a service provider to update the status of a service request.

- **Endpoint**: `PUT /api/provider/requests/{request_id}/status`

- **Description**: Update the status of a service request.

- **Authentication**: Requires Bearer token.

```curl
curl --location --request PUT 'http://localhost:8080/api/provider/service/7597' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...' \
--data '{
 "name":"houseKeeping",
 "description":"clean house",
 "price":401,
 "category":"HouseHold"

}'
```

### Path Parameters

- `request_id` (string) - The ID of the service request to be updated.

### Request Body

```json
{
  "name": "houseKeeping",
  "description": "clean house",
  "price": 401,
  "category": "HouseHold"
}
```

### Success Response
```json
{
  "status": "Success",
  "message": "Service updated successfully"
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
