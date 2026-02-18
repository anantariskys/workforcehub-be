# API Documentation

This directory contains detailed documentation for the WorkforceHub API endpoints.

## Modules

- [**App**](./app.md) - General application endpoints (Health Check).
- [**Authentication**](./auth.md) - Login, Register, Logout, Refresh Tokens.
- [**Users**](./users.md) - User management (CRUD).
- [**Employees**](./employees.md) - Employee profile management.
- [**Attendance**](./attendance.md) - Check-in/out, adjustments, and records.
- [**Leave Management**](./leave.md) - Leave requests, balances, and approvals.
- [**Payroll**](./payroll.md) - Salary components, payslip generation, and retrieval.
- [**Recruitment**](./recruitment.md) - Job postings and applicant tracking.
- [**Documents**](./documents.md) - Document upload and verification.
- [**Audit Logs**](./audit-logs.md) - System audit trail.

## General Information

- All API endpoints are prefixed with `/api` (or as configured in `main.ts`).
- Most endpoints require a Bearer Token for authentication.
- Responses follow a standard JSON structure.
