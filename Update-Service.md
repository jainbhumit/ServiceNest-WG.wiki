
---

#### **Update Service Request Status**

This endpoint allows a service provider to update the status of a service request.

- **Endpoint**: `PUT /api/provider/requests/{request_id}/status`

- **Description**: Update the status of a service request.

- **Authentication**: Requires Bearer token.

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
