
---

#### **Delete Service**


This endpoint allows a admin to remove an existing service.

- **Endpoint**: `DELETE /api/admin/services/{service_id}`

- **Description**: Remove a service from the database.

- **Authentication**: Requires Bearer token.

### Path Parameters

- `service_id` (string) - The ID of the service to be removed.

### Success Response
```json
{
    "status": "Success",
    "message": "Service deleted successfully"
}
```

### Error Response
```json
{
    "status": "Fail",
    "error_code":1006,
    "message": "Error deleting service"
    
}
```
