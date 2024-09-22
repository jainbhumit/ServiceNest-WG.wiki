# ServiceNest API Documentation
## Overview
The ServiceNest API provides endpoints for managing users, services, and service requests across different roles: Admin, Householder, and Service Provider. Each role has its respective features, such as managing profiles, services, requests, and reviews. The API follows REST principles and uses JWT-based authentication for secure interactions.

## Base URL
Local Server: http://localhost:8080
## Authentication
The API uses JWT-based authentication. You must include the token in the Authorization header in each request to secured endpoints.

## Tags
* ### Public: Publicly accessible endpoints (SignUp, Login).
* ### User: Endpoints for managing user profiles and general actions.
* ### Householder: Endpoints for householder-specific actions like searching and requesting services.
* ### Provider: Endpoints for service providers to manage services and requests.
* ### Admin: Endpoints for administrative actions like managing services and reports.
## Public Endpoints
### 1. Register a New User
**POST /api/signup**

**Summary:** Register a new user (Admin, Householder, or Service Provider).
**Request Body:**

* name: User's name (string)

* email: User's email (string)

* password: User's password (string)

**Responses:**

* 201: User registered successfully.

* 400: Bad request.

### 2. Login User
**POST /api/login**

**Summary:** Authenticate a user and generate a JWT token.

**Request Body:**

* email: User's email (string)

* password: User's password (string)

* **Responses:**

* 200: User logged in successfully and JWT returned.

* 401: Invalid credentials.

## User Endpoints
### 1. Get User Profile
**GET /api/user/profile**

**Summary:** Retrieve the profile of the authenticated user.
**Responses:**
* 200: User profile retrieved.

* 401: Unauthorized.
### 2. Update User Profile
**PUT /api/user/profile**

**Summary:** Update the authenticated user's profile.
**Request Body:**

* name: New name (string)

* email: New email (string)
**Responses:**

* 200: Profile updated successfully.

* 400: Bad request.

* 401: Unauthorized.

### 3. Get Approved Service Requests
**GET /api/user/service/request/approved**

**Summary:** Retrieve approved service requests for both Householders and Service Providers.

**Responses:**

* 200: Approved service requests retrieved.

* 401: Unauthorized.

### 4. View Available Services
**GET /api/user/services/available**

**Summary:** View available services for Admin and Householders.

**Responses:**

* 200: Available services retrieved.

* 401: Unauthorized.

## Householder Endpoints
### 1. Request a Service
**POST /api/householder/services/request**

**Summary:** Householder requests a service.

**Request Body:**

* service_id: ID of the service (string)

* date: Date of service (YYYY-MM-DD)

* time: Time of service (HH-MM)

**Responses:**

* 201: Service requested successfully.

* 400: Bad request.

* 401: Unauthorized.

## 2. Reschedule Service Request
**PUT /api/householder/services/request**

**Summary:** Reschedule an existing service request.

**Request Body:**

* request_id: ID of the service request (string)

* new_date: New date for the service (YYYY-MM-DD)

* new_time: New time for the service (HH-MM)

**Responses:**

* 200: Service request rescheduled.

* 400: Bad request.

* 401: Unauthorized.

### 3. Cancel Service Request
**PATCH /api/householder/services/request/{request_id}**

**Summary: **Cancel a service request by its ID.

**Path Parameter:**

* request_id: ID of the service request (string)

**Responses:**

* 200: Service request canceled.

* 400: Bad request.

* 401: Unauthorized.

### 4. View Booking History
**GET /api/householder/bookings**

**Summary:** View the booking history of the householder.

**Responses:**

* 200: Booking history retrieved.

* 401: Unauthorized.

### 5. Approve Service Request
**PUT /api/householder/services/request/approve**

**Summary: **Approve a service request made by a service provider.

**Responses:**

* 200: Service request approved.

* 400: Bad request.

* 401: Unauthorized.

## Service Provider Endpoints
### 1. Add a New Service
**POST /api/provider/service**

**Summary:** Add a new service.

**Request Body:**

* name: Service name (string)

* description: Service description (string)

* price: Service price (number)

**Responses:**

* 201: Service added successfully.

* 400: Bad request.

* 401: Unauthorized.

###  2. View All Services
**GET /api/provider/service**

**Summary: **View all services provided by the service provider.

**Responses:**

* 200: Services retrieved.

* 401: Unauthorized.

### 3. Update Service
**PUT /api/provider/service/{service_id}**

**Summary:** Update an existing service by its ID.

**Path Parameter:**

* service_id: ID of the service (string)

**Request Body:**

* name, description, price: New service details.

**Responses:**

* 200: Service updated.

* 400: Bad request.

* 401: Unauthorized.

### 4. Remove Service
**DELETE /api/provider/service/{service_id}**

**Summary:** Remove a service by its ID.

**Path Parameter:**

* service_id: ID of the service (string)

**Responses:**

* 204: Service removed successfully.

* 401: Unauthorized.

### 5. View Service Requests
**GET /api/provider/service/requests**

**Summary:** View all incoming service requests.

**Responses:**

* 200: Service requests retrieved.

* 401: Unauthorized.

### 6. Accept Service Request
**POST /api/provider/service/requests**

**Summary:** Accept a service request.

**Request Body:**

* request_id: ID of the service request (string)

* price: Accepted price for the service (number)

**Responses:**

* 200: Service request accepted.

* 400: Bad request.

* 401: Unauthorized.
## Admin Endpoints

### 1. Delete a Service
**DELETE /api/admin/services/{serviceID}**

**Summary:** Delete a service by its ID.

**Path Parameter:**

* serviceID: ID of the service (string)

**Responses:**

* 204: Service deleted.

* 401: Unauthorized.

### 2. Get Service Request Reports
**GET /api/admin/reports**

**Summary:** Retrieve reports of all service requests.

**Responses:**

* 200: Reports retrieved.

* 401: Unauthorized.
### 3. Deactivate a Service Provider
**PATCH /api/admin/deactivate/{providerID}**

**Summary:** Deactivate a service provider by their ID.

**Path Parameter:**

* providerID: ID of the service provider (string)

**Responses:**

* 200: Service provider deactivated.

* 401: Unauthorized.