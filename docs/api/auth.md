# Auth Module API Documentation

Base URL: `/auth`

## 1. Register
Register a new user.

- **URL**: `/auth/register`
- **Method**: `POST`
- **Auth Required**: No
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "password123",
    "firstName": "John",
    "lastName": "Doe"
    // ... other RegisterDto fields
  }
  ```
- **Response**: User registration details.

## 2. Login
Login user and retrieve tokens.

- **URL**: `/auth/login`
- **Method**: `POST`
- **Auth Required**: No
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "password123"
  }
  ```
- **Response**:
  ```json
  {
    "accessToken": "...",
    "refreshToken": "...",
    "user": { ... }
  }
  ```

## 3. Refresh Token
Refresh the access token using a refresh token.

- **URL**: `/auth/refresh`
- **Method**: `POST`
- **Auth Required**: Yes (Bearer Token - Refresh mechanism)
- **Body**:
  ```json
  {
    "refreshToken": "..."
  }
  ```
- **Response**: New access and refresh tokens.

## 4. Logout
Logout the current user.

- **URL**: `/auth/logout`
- **Method**: `POST`
- **Auth Required**: Yes (Bearer Token)
- **Response**: Success message.

## 5. Get Current User Profile
Retrieve the profile of the currently logged-in user.

- **URL**: `/auth/me`
- **Method**: `GET`
- **Auth Required**: Yes (Bearer Token)
- **Response**: User profile object.
