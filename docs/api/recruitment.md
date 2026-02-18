# Recruitment Module API Documentation

Base URL: `/recruitment`

## Job Postings

### 1. Create Job Posting
Create a new job opening.

- **URL**: `/recruitment/job-postings`
- **Method**: `POST`
- **Auth Required**: Yes (Role: ADMIN)
- **Body**: `CreateJobPostingDto`
- **Response**: Created job posting.

### 2. Get All Job Postings
List all job postings with pagination.

- **URL**: `/recruitment/job-postings`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Query Params**:
  - `page` (optional, default: 1): Page number.
  - `limit` (optional, default: 10): Number of items per page.
  - `search` (optional): Search by title.
  - `isOpen` (optional): Filter by open/closed status (boolean).
- **Response**:
  ```json
  {
    "data": [
      {
        "id": 1,
        "title": "Backend Developer",
        "isOpen": true,
        "_count": { "applicants": 5 },
        ...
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

### 3. Get Job Posting by ID
Get details of a specific job posting.

- **URL**: `/recruitment/job-postings/:id`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Params**:
  - `id`: Job Posting ID.
- **Response**: Job posting details.

### 4. Update Job Posting
Update a job posting.

- **URL**: `/recruitment/job-postings/:id`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Job Posting ID.
- **Body**: `UpdateJobPostingDto`
- **Response**: Updated job posting.

### 5. Delete Job Posting
Remove a job posting.

- **URL**: `/recruitment/job-postings/:id`
- **Method**: `DELETE`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Job Posting ID.
- **Response**: Success message.

## Applicants

### 6. Create Applicant
Register a new applicant for a job.

- **URL**: `/recruitment/applicants`
- **Method**: `POST`
- **Auth Required**: Yes (Role: ADMIN)
- **Body**: `CreateApplicantDto`
- **Response**: Created applicant record.

### 7. Get All Applicants
List all applicants with pagination.

- **URL**: `/recruitment/applicants`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Query Params**:
  - `page` (optional, default: 1): Page number.
  - `limit` (optional, default: 10): Number of items per page.
  - `search` (optional): Search by name or email.
  - `jobPostingId` (optional): Filter by Job Posting ID.
- **Response**:
  ```json
  {
    "data": [
      {
        "id": 1,
        "name": "Jane Doe",
        "email": "jane@example.com",
        "jobPosting": { "title": "Backend Developer" },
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

### 8. Get Applicant by ID
Get details of specific applicant.

- **URL**: `/recruitment/applicants/:id`
- **Method**: `GET`
- **Auth Required**: Yes (Role: ADMIN, MANAGER)
- **Params**:
  - `id`: Applicant ID.
- **Response**: Applicant details.

### 9. Update Applicant
Update applicant status or details.

- **URL**: `/recruitment/applicants/:id`
- **Method**: `PATCH`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Applicant ID.
- **Body**: `UpdateApplicantDto`
- **Response**: Updated applicant.

### 10. Delete Applicant
Remove an applicant record.

- **URL**: `/recruitment/applicants/:id`
- **Method**: `DELETE`
- **Auth Required**: Yes (Role: ADMIN)
- **Params**:
  - `id`: Applicant ID.
- **Response**: Success message.
