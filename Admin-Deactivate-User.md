
---

#### **Deactivate User**

This endpoint allows the admin to deactivate a user account.

- **Endpoint**: `PATCH /api/admin/deactivate/{user_id}`

- **Description**: Deactivates a user by their ID.

- **Authentication**: Requires Bearer token.

### Path Parameters

- `user_id` (string) - The ID of the user to be deactivated.

```curl
curl --location --request PATCH 'http://localhost:8080/api/admin/deactivate/b95d8931-40d5-4b17-9eef-152232a4882c' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...'
```

### Response

```json
{
    "status": "Success",
    "message": "Account deactivated successfully"
}
```
### Error Response
```json
{
    "status": "Fail",
    "error_code":1006,
    "message": "Error deactivating account"
}
```
