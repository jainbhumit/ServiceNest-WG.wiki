
---
#### **Add Review**

This endpoint allows a householder to add a review for a completed service.

- **Endpoint**: `POST /api/householder/review`

- **Description**: Add a review for a service.

- **Authentication**: Requires Bearer token.

```curl
curl -X POST "http://localhost:8080/api/user/reviews" \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d '{"service_id": "1950", "rating": 4, "comment": "Great service!"}'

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
