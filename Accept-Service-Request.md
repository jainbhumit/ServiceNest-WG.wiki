
---

#### **Accept Service Request**

This endpoint allows a service provider to accept a service request from a householder.

- **Endpoint**: `POST /api/provider/requests/{request_id}/accept`

- **Description**: Accept a pending service request.

- **Authentication**: Requires Bearer token.
```curl
curl --location 'http://localhost:8080/api/provider/service/requests' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJhdXRo...' \
--data '{
    "request_id":"6053",
    "price":"700"
}'
```
### Request

{
    "request_id":"1234",
    "price":"700"
}

### Response

```json
{
  "status": "Success",
  "message": "Service request accepted successfully"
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
```json

{
  "status": "Fail",
  "error_code":1001,
  "message": "Error accepting service request"
}

```