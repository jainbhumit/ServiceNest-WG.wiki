
---
#### **Add Review**

This endpoint allows a householder to add a review for a completed service.

- **Endpoint**: `POST /api/householder/review`

- **Description**: Add a review for a service.

- **Authentication**: Requires Bearer token.

```curl
curl --location 'http://localhost:8080/api/householder/review' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cC...' \
--data '{
    "service_id":"7597",
    "provider_id":"ab8ec7e7-2c2b-4786-9fd4-873074e09a1e",
    "review_text":"Excellent great experience",
    "rating":4
}'

```
### Request Body

```json
{
  "service_id": "1950",
  "provider_id":"sjcjacbsanc...",
  "review_text":"good",
  "rating": 4
}
```
### Sucess Response
```json
{
  "status": "Success",
  "message": "Review added successfully"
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
  "error_code":1006,
  "message": "Failed to submit review"
}

```
