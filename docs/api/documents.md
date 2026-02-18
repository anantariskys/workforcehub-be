# Documents Module API Documentation

Base URL: `/documents`

## 1. Upload Document
Upload a new document for an employee.

- **URL**: `/documents`
- **Method**: `POST`
- **Auth Required**: Yes
- **Body**: `CreateDocumentDto`
- **Response**: Created document record.

## 2. Get All Documents
Retrieve documents, optionally filtered by employee.

- **URL**: `/documents`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Query Params**:
  - `employeeId` (optional): Filter by Employee ID.
- **Response**: Array of document records.

## 3. Get Document by ID
Retrieve specific document details.

- **URL**: `/documents/:id`
- **Method**: `GET`
- **Auth Required**: Yes
- **Params**:
  - `id`: Document ID.
- **Response**: Document record.

## 4. Update Document
Update document details.

- **URL**: `/documents/:id`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Document ID.
- **Body**: `UpdateDocumentDto`
- **Response**: Updated document record.

## 5. Delete Document
Remove a document.

- **URL**: `/documents/:id`
- **Method**: `DELETE`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Document ID.
- **Response**: Success message.

## 6. Verify Document
Mark a document as verified or valid/invalid.

- **URL**: `/documents/:id/verify`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Document ID.
- **Body**:
  ```json
  {
    "isValid": true
  }
  ```
- **Response**: Updated document record.
