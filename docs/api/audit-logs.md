# Audit Logs Module API Documentation

Base URL: `/audit-logs`

## 1. Get Audit Logs
Retrieve system audit logs with optional filtering.

- **URL**: `/audit-logs`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN)
- **Query Params**:
  - `userId` (optional): Filter by User ID.
  - `action` (optional): Filter by action type.
- **Response**: Array of log entries.
