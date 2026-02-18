# Attendance Module API Documentation

Base URL: `/attendance`

## 1. Check In
Record a check-in time for the employee.

- **URL**: `/attendance/check-in`
- **Method**: `POST`
- **Auth Required**: Yes (Bearer Token)
- **Body**:
  ```json
  {
    "employeeId": 1 // Optional, for Admin/Manager to check in on behalf of employee
  }
  ```
- **Response**: Attendance record.

## 2. Check Out
Record a check-out time for the employee.

- **URL**: `/attendance/check-out`
- **Method**: `POST`
- **Auth Required**: Yes (Bearer Token)
- **Body**:
  ```json
  {
    "employeeId": 1 // Optional
  }
  ```
- **Response**: Updated attendance record.

## 3. Get My Attendance
Retrieve attendance records for the logged-in user.

- **URL**: `/attendance/my-attendance`
- **Method**: `GET`
- **Auth Required**: Yes
- **Query Params**:
  - `month` (optional): Filter by month (1-12).
  - `year` (optional): Filter by year.
- **Response**: Array of attendance records.

## 4. Get All Attendance
Retrieve attendance records for all employees on a specific date with pagination.

- **URL**: `/attendance/all`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Query Params**:
  - `page` (optional, default: 1): Page number.
  - `limit` (optional, default: 10): Number of items per page.
  - `search` (optional): Search by employee name or nik.
  - `date` (optional): Filter by specific date (ISO string).
- **Response**:
  ```json
  {
    "data": [
      {
        "id": 1,
        "date": "2023-10-27T00:00:00.000Z",
        "timeIn": "2023-10-27T08:00:00.000Z",
        "timeOut": "2023-10-27T17:00:00.000Z",
        "employee": {
            "name": "John Doe",
            "nik": "EMP001",
            ...
        }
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

## 5. Manual Adjustment
Manually adjust attendance records (e.g., for missed punches).

- **URL**: `/attendance/manual-adjustment/:id`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Attendance ID.
- **Body**: `ManualAdjustmentDto`
  ```json
  {
    "timeIn": "2023-10-27T09:00:00Z",
    "timeOut": "2023-10-27T17:00:00Z",
    "reason": "System error"
  }
  ```
- **Response**: Updated attendance record.
