# Leave Management Module API Documentation

Base URL: `/leave`

## 1. Create Leave Request
Submit a new leave request.

- **URL**: `/leave/request`
- **Method**: `POST`
- **Auth Required**: Yes (Bearer Token)
- **Body**: `CreateLeaveRequestDto`
- **Response**: Created leave request.

## 2. Get My Leave Requests
Retrieve leave requests for the current user.

- **URL**: `/leave/my-requests`
- **Method**: `GET`
- **Auth Required**: Yes
- **Response**: Array of leave requests.

## 3. Get My Leave Balance
Check current leave balance.

- **URL**: `/leave/my-balance`
- **Method**: `GET`
- **Auth Required**: Yes
- **Response**:
  ```json
  {
    "balance": 12
  }
  ```

## 4. Get All Leave Requests
Retrieve all leave requests (Admin/Manager) with pagination.

- **URL**: `/leave/all`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Query Params**:
  - `page` (optional, default: 1): Page number.
  - `limit` (optional, default: 10): Number of items per page.
  - `search` (optional): Search by employee name or nik.
  - `status` (optional): Filter by leave status (e.g., PENDING, APPROVED).
- **Response**:
  ```json
  {
    "data": [
      {
        "id": 1,
        "type": "ANNUAL",
        "status": "PENDING",
        "startDate": "2023-11-01T00:00:00.000Z",
        "endDate": "2023-11-03T00:00:00.000Z",
        "employee": {
            "name": "John Doe",
            "nik": "EMP001",
            ...
        }
      }
    ],
    "meta": {
      "total": 20,
      "lastPage": 2,
      "currentPage": 1,
      "perPage": 10,
      "prev": null,
      "next": 2
    }
  }
  ```

## 5. Approve Leave Request
Approve a specific leave request.

- **URL**: `/leave/:id/approve`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Params**:
  - `id`: Leave Request ID.
- **Response**: Updated leave request.

## 6. Reject Leave Request
Reject a specific leave request.

- **URL**: `/leave/:id/reject`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Params**:
  - `id`: Leave Request ID.
- **Body**: `RejectLeaveDto`
  ```json
  {
    "reason": "Not enough balance"
  }
  ```
- **Response**: Updated leave request.
