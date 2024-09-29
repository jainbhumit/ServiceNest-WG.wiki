# View Reviews API

This endpoint allows a service provider to view all reviews associated with their services.

- **Endpoint**: `GET /api/provider/reviews`

- **Description**: Fetches all reviews for the services offered by the service provider.

- **Authentication**: Requires Bearer token.

```curl
curl -X GET "http://localhost:8080/api/provider/reviews" \
-H "Authorization: Bearer <token>"

```
### Success Response

```json
{
    "status": "Success",
    "message": "Reviews fetched successfully",
    "data": [
        {
            "id": "231",
            "service_id": "1950",
            "householder_id": "c195c6c5-..",
            "provider_id": "ab8ec7e7...",
            "rating": 4,
            "comments": "Excellent great experience",
            "review_date": "2024-09-22T13:47:02Z"
        },
  ]
}
```
### Error Response
```json

{
  "status": "Fail",
  "error_code":1003,
  "message": "Failed to fetch reviews"
}

```