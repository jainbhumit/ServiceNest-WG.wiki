
---

#### **Accept Service Request**

This endpoint allows a service provider to accept a service request from a householder.

- **Endpoint**: `POST /api/provider/service/requests`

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
```json
{
    "request_id":"1234",
    "price":"700"
}
```
### Success Response

```json
{
  "status": "Success",
  "message": "Request accept successfully"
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