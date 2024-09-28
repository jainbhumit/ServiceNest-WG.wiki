# Sign Up API

This endpoint allows a new user to sign up as a householder, service provider, or admin.

- **Endpoint**: `POST /signup`
- **Description**: Sign up a new user.

### Request Body

```json
{
  "name": "John Doe",
  "email": "johndoe@gmail.com",
  "password": "password",
  "role": "Householder",
  "address": "123 Main St",
  "contact": "1234567891"
}


