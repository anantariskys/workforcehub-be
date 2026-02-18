# Employees Module API Documentation

Base URL: `/employees`

## 1. Create Employee (Admin)
Create a new employee record. Accessible only by Admins.

- **URL**: `/employees`
- **Method**: `POST`
- **Auth Required**: Yes (Bearer Token, Role: ADMIN)
- **Body**: `CreateEmployeeDto`
- **Response**: Created employee object.

## 2. Get All Employees
Retrieve a list of employees with pagination and filters. Accessible by Admins and Managers.

- **URL**: `/employees`
- **Method**: `GET`
- **Auth Required**: Yes (Bearer Token, Role: ADMIN, MANAGER)
- **Query Params**:
  - `page` (optional, default: 1): Page number.
  - `limit` (optional, default: 10): Number of items per page.
  - `division` (optional): Filter by division name.
  - `status` (optional): Filter by employee status (e.g., ACTIVE, INACTIVE).
  - `search` (optional): Search term for name, nik, or position.
- **Response**:
  ```json
  {
    "data": [
      {
        "id": 1,
        "nik": "EMP001",
        "name": "John Doe",
        "position": "Software Engineer",
        "division": "IT",
        ...
      }
    ],
    "meta": {
      "total": 50,
      "lastPage": 5,
      "currentPage": 1,
      "perPage": 10,
      "prev": null,
      "next": 2
    }
  }
  ```

## 3. Get Employee by ID
Retrieve details of a specific employee. Accessible by Admins and Managers.

- **URL**: `/employees/:id`
- **Method**: `GET`
- **Auth Required**: Yes (Bearer Token, Role: ADMIN, MANAGER)
- **Params**:
  - `id`: Employee ID (integer)
- **Response**: Employee object.

## 4. Update Employee
Update an employee's information. Accessible only by Admins.

- **URL**: `/employees/:id`
- **Method**: `PATCH`
- **Auth Required**: Yes (Bearer Token, Role: ADMIN)
- **Params**:
  - `id`: Employee ID (integer)
- **Body**: `UpdateEmployeeDto`
- **Response**: Updated employee object.

## 5. Delete Employee
Remove an employee record. Accessible only by Admins.

- **URL**: `/employees/:id`
- **Method**: `DELETE`
- **Auth Required**: Yes (Bearer Token, Role: ADMIN)
- **Params**:
  - `id`: Employee ID (integer)
- **Response**: Success message.
