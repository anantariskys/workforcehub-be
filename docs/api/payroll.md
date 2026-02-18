# Payroll Module API Documentation

Base URL: `/payroll`

## 1. Create Salary Component
Define salary components for an employee.

- **URL**: `/payroll/salary-component`
- **Method**: `POST`
- **Auth Required**: Yes (Role: ADMIN)
- **Body**: `CreateSalaryComponentDto`
- **Response**: Created component.

## 2. Update Salary Component
Update salary components for an employee.

- **URL**: `/payroll/salary-component/:employeeId`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `employeeId`: Employee ID.
- **Body**: `UpdateSalaryComponentDto`
- **Response**: Updated component.

## 3. Get Salary Component
Retrieve salary structure for an employee.

- **URL**: `/payroll/salary-component/:employeeId`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `employeeId`: Employee ID.
- **Response**: Salary component details.

## 4. Generate Payslips
Generate payslips for all employees for a specific month/year.

- **URL**: `/payroll/generate`
- **Method**: `POST`
- **Auth Required**: Yes (Role: ADMIN)
- **Body**: `GeneratePayslipsDto`
  ```json
  {
    "month": 10,
    "year": 2023
  }
  ```
- **Response**: Success message/result.

## 5. Get All Payslips
Retrieve generated payslips (Admin only).

- **URL**: `/payroll/payslips`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN)
- **Query Params**:
  - `month` (optional)
  - `year` (optional)
- **Response**: Array of payslips.

## 6. Get My Payslips
Retrieve payslips for the current user.

- **URL**: `/payroll/my-payslips`
- **Method**: `GET`
- **Auth Required**: Yes
- **Response**: Array of payslips.

## 7. Get Payslip by ID
Retrieve a specific payslip.

- **URL**: `/payroll/payslip/:id`
- **Method**: `GET`
- **Auth Required**: Yes
- **Params**:
  - `id`: Payslip ID.
- **Response**: Payslip details.
