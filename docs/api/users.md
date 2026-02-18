# Users Module API Documentation

Base URL: `/users`

## 1. Create User
Create a new user.

- **URL**: `/users`
- **Method**: `POST`
- **Auth Required**: Yes (Typically)
- **Body**: `CreateUserDto`
- **Response**: Created user object.

## 2. Retrieve All Users
Get a list of all users with pagination and search.

- **URL**: `/users`
- **Method**: `GET`
- **Auth Required**: Yes
- **Query Params**:
  - `page` (optional, default: 1): Page number.
  - `limit` (optional, default: 10): Number of items per page.
  - `search` (optional): Search by email.
- **Response**:
  ```json
  {
    "data": [
      {
        "id": 1,
        "email": "user@example.com",
        "role": "EMPLOYEE",
        "employee": {
            "name": "John Doe",
            "avatarUrl": "..."
        }
        ...
      }
    ],
    "meta": {
      "total": 100,
      "lastPage": 10,
      "currentPage": 1,
      "perPage": 10,
      "prev": null,
      "next": 2
    }
  }
  ```

## 3. Retrieve User by ID
Get a specific user's details.

- **URL**: `/users/:id`
- **Method**: `GET`
- **Auth Required**: Yes
- **Params**:
  - `id`: User ID (integer)
- **Response**: User object.

## 4. Update User
Update a user's details.

- **URL**: `/users/:id`
- **Method**: `PATCH`
- **Auth Required**: Yes
- **Params**:
  - `id`: User ID (integer)
- **Body**: `UpdateUserDto`
- **Response**: Updated user object.

## 5. Delete User
Remove a user from the system.

- **URL**: `/users/:id`
- **Method**: `DELETE`
- **Auth Required**: Yes
- **Params**:
  - `id`: User ID (integer)
- **Response**: Usage success/failure.
