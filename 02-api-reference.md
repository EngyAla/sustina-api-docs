# API Reference

All endpoints are prefixed with `/api`. Example: `GET /api/sectors`.

---

## 1. Classification (Public)

No authentication required. Used during registration to select the organization's industry.

### 1.1 List Sectors

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/sectors` |
| **Auth** | None |

**Response (200):**

```json
[
  { "id": "5d7bcb03-9bed-48a0-927a-50b1845b62b1", "name": "Energy & Utilities" },
  { "id": "8ff80648-df60-4096-8505-3808ba94600b", "name": "Technology" },
  { "id": "301ef121-157b-49ab-9358-55549defd285", "name": "Manufacturing" },
  { "id": "2d9cb064-9c79-47d2-b9a4-65dd1bb11531", "name": "Financial Services" }
]
```

**IDs:** Each `id` is a **UUID** identifying a Sector. Use it to fetch industries.

### 1.2 List Industries by Sector

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/sectors/:sectorId/industries` |
| **Auth** | None |

**Path Parameters:**

| Param | Type | Description | Source |
|-------|------|-------------|--------|
| `sectorId` | UUID | Sector ID | `GET /api/sectors` → `id` field |

**Response (200):**

```json
[
  { "id": "de58617a-d8ac-4f3f-9c66-83d92c4fe012", "name": "Renewable Energy" }
]
```

**Error (404):** If `sectorId` does not exist.

```json
{ "message": "Sector not found", "error": "Not Found", "statusCode": 404 }
```

### 1.3 List Sub-Industries by Industry

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/industries/:industryId/sub-industries` |
| **Auth** | None |

**Path Parameters:**

| Param | Type | Description | Source |
|-------|------|-------------|--------|
| `industryId` | UUID | Industry ID | `GET /api/sectors/:sectorId/industries` → `id` field |

**Response (200):**

```json
[
  { "id": "3e3b3983-63a0-4744-bce2-ea3973c7e0c6", "name": "Solar Power" },
  { "id": "c4ebdcd1-e8a0-4282-95a7-e9f49605a024", "name": "Wind Power" }
]
```

**IDs:** The `id` from this response is the `subIndustryId` required for organization registration.

---

## 2. Registration (Public)

### 2.1 Register Organization

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/registration/organizations` |
| **Auth** | None |
| **Content-Type** | `multipart/form-data` |

**Request Body (form-data):**

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `legalName` | string | Yes | 2–200 chars |
| `hqCountry` | string | Yes | 2–100 chars |
| `firstReportingYear` | integer | Yes | 2000–2100 |
| `subIndustryId` | UUID | Yes | Must be an active sub-industry. Obtained from `GET /api/industries/:id/sub-industries` |
| `email` | string | Yes | Valid email, max 254 chars |
| `password` | string | Yes | 12–128 chars, must include uppercase, lowercase, number, special char (`@$!%*?&`) |
| `confirmPassword` | string | Yes | Must match `password` |
| `termsAccepted` | boolean | Yes | Must be `true` |
| `verificationDocument` | file (PDF) | Yes | PDF only, max 25 MB |

**Success Response (201):**

```json
{
  "message": "Organization registration submitted successfully",
  "registration": {
    "id": "52f49545-b863-4ac2-92da-2d9c632fab70",
    "referenceCode": "SUS-REG-2026-257AAC63",
    "status": "PENDING",
    "submittedAt": "2026-11-05T18:40:52.882Z"
  },
  "organization": {
    "id": "8172f58e-be41-4581-a88a-4390d7050b92",
    "legalName": "Nile Sustainable Industries",
    "status": "PENDING",
    "hqCountry": "Egypt",
    "firstReportingYear": 2026
  },
  "admin": {
    "email": "admin@company.com",
    "status": "PENDING"
  },
  "document": {
    "id": "cbc66854-57d5-41a4-a877-9a4c6ffd349e",
    "originalFileName": "verification.pdf",
    "sha256": "24567786f1026e66...",
    "scanStatus": "PENDING"
  }
}
```

> **Important:** The organization and admin user are created with `PENDING` status. The user **cannot log in** until a SUPER_ADMIN approves the registration.

**Key Errors:**

| Status | Message |
|--------|---------|
| 400 | `Password and confirm password do not match` |
| 400 | `Selected SubIndustry is invalid or inactive` |
| 400 | `Only PDF files are allowed` |
| 400 | `Verification document is required` |
| 409 | `This email is already registered` |
| 422 | `The uploaded document was rejected because malware was detected` |

---

## 3. Authentication

See [01-setup-and-authentication.md](./01-setup-and-authentication.md) for detailed auth flow. Summary of endpoints:

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/api/auth/login` | POST | No | Login, get access token + refresh cookie |
| `/api/auth/refresh` | POST | Cookie | Rotate tokens |
| `/api/auth/logout` | POST | Cookie | Revoke session, clear cookie |
| `/api/auth/forgot-password` | POST | No | Request password reset OTP |
| `/api/auth/reset-password` | POST | No | Reset password with OTP |
| `/api/auth/me` | GET | Bearer | Get current user profile |

---

## 4. Admin — Registration Management

All endpoints require `SUPER_ADMIN` role.

### 4.1 List Registrations

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/admin/registrations` |
| **Auth** | Bearer (SUPER_ADMIN) |

**Query Parameters:**

| Param | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `status` | string | No | — | Filter: `PENDING`, `APPROVED`, or `REJECTED` |
| `page` | integer | No | 1 | Page number (≥ 1) |
| `limit` | integer | No | 10 | Items per page (1–100) |

**Response (200):**

```json
{
  "data": [
    {
      "id": "52f49545-...",
      "referenceCode": "SUS-REG-2026-257AAC63",
      "status": "PENDING",
      "submittedAt": "2026-11-05T18:40:52.882Z",
      "organization": {
        "id": "8172f58e-...",
        "legalName": "Nile Sustainable Industries",
        "hqCountry": "Egypt",
        "status": "PENDING"
      },
      "submittedBy": {
        "id": "a829474b-...",
        "email": "admin@company.com",
        "status": "PENDING"
      },
      "documents": [
        {
          "id": "cbc66854-...",
          "originalFileName": "verification.pdf",
          "mimeType": "application/pdf",
          "sizeBytes": 859772,
          "scanStatus": "PENDING"
        }
      ]
    }
  ],
  "pagination": {
    "total": 6,
    "page": 1,
    "limit": 10,
    "totalPages": 1
  }
}
```

### 4.2 Get Registration Details

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/admin/registrations/:referenceCode` |
| **Auth** | Bearer (SUPER_ADMIN) |

**Path Parameters:**

| Param | Type | Description | Source |
|-------|------|-------------|--------|
| `referenceCode` | string | Registration reference code (e.g., `SUS-REG-2026-257AAC63`) | `GET /api/admin/registrations` → `referenceCode` field |

Returns full registration details including the organization's sector → industry → sub-industry hierarchy, documents with SHA-256 hashes, and reviewer information.

### 4.3 Approve Registration

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/admin/registrations/:referenceCode/approve` |
| **Auth** | Bearer (SUPER_ADMIN) |

No request body. The `referenceCode` is in the URL.

**Prerequisites:** All documents must have `scanStatus: "CLEAN"`. The registration must be `PENDING`.

**Success Response (200):**

```json
{
  "message": "Registration approved successfully",
  "referenceCode": "SUS-REG-2026-FB42B855",
  "status": "APPROVED",
  "organizationId": "7c7d7bbb-...",
  "adminId": "33af0657-...",
  "emailNotification": {
    "status": "SENT",
    "message": "Approval email accepted by the mail server"
  }
}
```

**Side Effects:** Organization status → `ACTIVE`, admin user status → `ACTIVE`. An approval email is sent.

**Key Errors:**

| Status | Message |
|--------|---------|
| 404 | `Registration request not found` |
| 409 | `This registration request has already been reviewed` |
| 409 | `Registration cannot be approved until all documents pass security scanning` |

### 4.4 Reject Registration

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/admin/registrations/:referenceCode/reject` |
| **Auth** | Bearer (SUPER_ADMIN) |

**Request Body:**

```json
{
  "reason": "The submitted verification document requires correction."
}
```

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `reason` | string | Yes | 10–1000 chars |

**Success Response (200):**

```json
{
  "message": "Registration rejected successfully",
  "referenceCode": "SUS-REG-2026-257AAC63",
  "status": "REJECTED",
  "reason": "The submitted verification document requires correction.",
  "emailNotification": { "status": "SENT", "message": "..." }
}
```

### 4.5 Get Document Access URL

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/admin/registrations/:referenceCode/documents/:documentId/access` |
| **Auth** | Bearer (SUPER_ADMIN) |

**Path Parameters:**

| Param | Type | Description | Source |
|-------|------|-------------|--------|
| `referenceCode` | string | Registration reference code | From registration listing/details |
| `documentId` | UUID | Document ID | `GET /api/admin/registrations/:code` → `documents[].id` |

**Query Parameters:**

| Param | Type | Default | Values |
|-------|------|---------|--------|
| `mode` | string | `view` | `view` or `download` |

**Response (200):**

```json
{
  "message": "Document access URL generated successfully",
  "document": {
    "id": "cbc66854-...",
    "originalFileName": "verification.pdf",
    "mimeType": "application/pdf",
    "scanStatus": "CLEAN"
  },
  "access": {
    "url": "https://res.cloudinary.com/...",
    "mode": "view",
    "expiresAt": "2026-11-06T03:20:33.000Z"
  }
}
```

> The URL expires after **5 minutes**. Infected or failed documents cannot be accessed.

---

## 5. Organizations

### 5.1 Get My Organization

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/organizations/me` |
| **Auth** | Bearer |
| **Permission** | `VIEW` (ORG_ADMIN always has access) |

**Response (200):**

```json
{
  "id": "7c7d7bbb-559b-4641-80ac-b598243c53e2",
  "legalName": "Nile Sustainable Industries",
  "hqCountry": "Egypt",
  "firstReportingYear": 2026,
  "status": "ACTIVE",
  "subIndustryId": "3e3b3983-63a0-4744-bce2-ea3973c7e0c6",
  "createdAt": "2026-11-05T18:40:52.859Z",
  "updatedAt": "2026-11-05T18:40:52.859Z"
}
```

---

## 6. Departments

### 6.1 List My Departments

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/departments` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

**Response (200):**

```json
{
  "departments": [
    { "id": "aaa-...", "name": "HR", "sortOrder": 1 },
    { "id": "bbb-...", "name": "Engineering", "sortOrder": 2 },
    { "id": "ccc-...", "name": "Transportation", "sortOrder": 3 }
  ],
  "total": 11
}
```

Default departments created on registration: HR, Engineering, Transportation, HSE, House Keeping, Legal Function, Internal Audit, Compliance, Supply Chain, Guest Relations, IT.

**IDs:** Each `id` is a **UUID** (`departmentId`). Used when creating employees or filtering data entries.

---

## 7. Employees

All endpoints require `ORG_ADMIN` role. The organization is automatically determined from the authenticated user.

### 7.1 List Employees

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/employees` |
| **Auth** | Bearer (ORG_ADMIN) |

**Query Parameters:**

| Param | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `page` | integer | No | 1 | Page number (≥ 1) |
| `limit` | integer | No | 10 | Items per page (1–100) |
| `search` | string | No | — | Search by firstName, lastName, or email (case-insensitive) |
| `departmentId` | UUID | No | — | Filter by department. ID from `GET /api/data-management/overview` |
| `status` | string | No | — | Filter: `PENDING`, `ACTIVE`, or `SUSPENDED` |

**Response (200):**

```json
{
  "employees": [
    {
      "id": "employee-uuid",
      "firstName": "Ahmed",
      "lastName": "Hassan",
      "email": "ahmed@company.com",
      "status": "ACTIVE",
      "createdAt": "2026-11-10T...",
      "department": { "id": "dept-uuid", "name": "HR" },
      "permissions": [
        {
          "id": "perm-uuid",
          "name": "ESG Data Contributor",
          "description": "Can view, enter data and upload files",
          "isActive": true,
          "operations": ["VIEW", "DATA_ENTRY", "FILE_UPLOAD"]
        }
      ]
    }
  ],
  "pagination": {
    "total": 5,
    "page": 1,
    "limit": 10,
    "totalPages": 1
  }
}
```

### 7.2 Create Employee

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/employees` |
| **Auth** | Bearer (ORG_ADMIN) |

**Request Body:**

```json
{
  "firstName": "Ahmed",
  "lastName": "Hassan",
  "email": "ahmed@company.com",
  "departmentId": "department-uuid",
  "permissionIds": ["permission-uuid-1", "permission-uuid-2"]
}
```

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `firstName` | string | Yes | Non-empty, max 50 chars |
| `lastName` | string | Yes | Non-empty, max 50 chars |
| `email` | string | Yes | Valid email |
| `departmentId` | UUID | Yes | Must be an active department in the same organization. From `GET /api/data-management/overview` → `departments[].id` |
| `permissionIds` | UUID[] | Yes | Non-empty, unique UUIDs. Must be active permissions in the same organization. From `GET /api/permissions` |

**Success Response (201):**

Returns the created employee with `status: "PENDING"`, plus an invitation object with `expiresAt`. An invitation email is sent to the employee.

**Key Errors:**

| Status | Message |
|--------|---------|
| 400 | `Department does not exist or is inactive` |
| 400 | `One or more permissions do not exist, are inactive, or do not belong to this organization` |
| 409 | `This email is already registered` |

### 7.3 Get Employee Details

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/employees/:id` |
| **Auth** | Bearer (ORG_ADMIN) |

**Path Parameters:**

| Param | Type | Description | Source |
|-------|------|-------------|--------|
| `id` | UUID | Employee's user ID | `GET /api/employees` → `employees[].id` |

### 7.4 Update Employee

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/employees/:id` |
| **Auth** | Bearer (ORG_ADMIN) |

**Request Body (all fields optional):**

```json
{
  "firstName": "Updated Name",
  "lastName": "Updated Last",
  "departmentId": "new-department-uuid",
  "permissionIds": ["perm-uuid-1"],
  "password": "NewPassword1a"
}
```

| Field | Type | Validation |
|-------|------|------------|
| `firstName` | string | Max 100 chars |
| `lastName` | string | Max 100 chars |
| `departmentId` | UUID | Must be active department in same org |
| `permissionIds` | UUID[] | Replaces all current assignments. If empty array, removes all permissions |
| `password` | string | 8–30 chars, must contain letters and numbers |

> **Note:** If `password` is updated, all the employee's existing sessions are revoked.

> **Discrepancy:** The password validation for employee update (8 chars, letters+numbers) is weaker than login/registration (12 chars, uppercase+lowercase+number+special). This is as implemented in the codebase.

### 7.5 Deactivate Employee

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/employees/:id/deactivate` |
| **Auth** | Bearer (ORG_ADMIN) |

No request body. Only `ACTIVE` employees can be deactivated. Sets status to `SUSPENDED` and revokes all sessions.

### 7.6 Activate Employee

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/employees/:id/activate` |
| **Auth** | Bearer (ORG_ADMIN) |

No request body. Only `SUSPENDED` employees with a set password can be activated.

### 7.7 Delete Employee (Soft Delete)

| | |
|---|---|
| **Method** | `DELETE` |
| **Path** | `/api/employees/:id` |
| **Auth** | Bearer (ORG_ADMIN) |

Soft-deletes the employee (sets `deletedAt`, status → `SUSPENDED`, revokes sessions and invitations).

**Response (200):**

```json
{ "message": "Employee deleted successfully" }
```

### 7.8 Resend Invitation

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/employees/:id/resend-invitation` |
| **Auth** | Bearer (ORG_ADMIN) |

Resends the invitation email with a new token. Only for `PENDING` employees who haven't set a password.

### 7.9 Accept Invitation (Public)

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/employees/accept-invitation` |
| **Auth** | None |

**Request Body:**

```json
{
  "token": "hex-invitation-token-from-email",
  "password": "SecurePassword1!",
  "confirmPassword": "SecurePassword1!"
}
```

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `token` | string | Yes | Non-empty. From the invitation email link |
| `password` | string | Yes | 8–72 chars |
| `confirmPassword` | string | Yes | Must match `password` |

**Success Response (200):**

```json
{ "message": "Invitation accepted successfully. You can now log in." }
```

---

## 8. Permissions

Custom permission bundles that group operations and are assigned to employees. All endpoints require `ORG_ADMIN` role.

**Available Operations:**

| Operation | Description |
|-----------|-------------|
| `VIEW` | Read access (required in every permission) |
| `DATA_ENTRY` | Can create ESG data entries |
| `FILE_UPLOAD` | Can upload supporting documents |
| `EDIT` | Can edit records |
| `DELETE` | Can delete records |

### 8.1 Create Permission

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/permissions` |
| **Auth** | Bearer (ORG_ADMIN) |

**Request Body:**

```json
{
  "name": "ESG Data Contributor",
  "description": "Can view, enter data and upload files",
  "operations": ["VIEW", "DATA_ENTRY", "FILE_UPLOAD"]
}
```

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `name` | string | Yes | Non-empty, max 100 chars. Unique per organization |
| `description` | string | No | Max 500 chars |
| `operations` | string[] | Yes | At least 1 item. Must include `VIEW`. Values: `VIEW`, `DATA_ENTRY`, `FILE_UPLOAD`, `EDIT`, `DELETE` |

**Response (200):**

```json
{
  "message": "Permission created successfully.",
  "data": {
    "id": "f006a55d-fa73-4e47-9246-b892f6ab272d",
    "name": "ESG Data Contributor",
    "description": "Can view, enter data and upload files",
    "isActive": true,
    "organizationId": "5e48c992-...",
    "operations": [
      { "id": "op-uuid-1", "permissionId": "f006a55d-...", "operation": "VIEW", "createdAt": "..." },
      { "id": "op-uuid-2", "permissionId": "f006a55d-...", "operation": "DATA_ENTRY", "createdAt": "..." }
    ],
    "_count": { "assignedEmployees": 0 }
  }
}
```

### 8.2 List Permissions

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/permissions` |
| **Auth** | Bearer (ORG_ADMIN) |

**Query Parameters:**

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `search` | string | — | Search by name or description (case-insensitive) |
| `status` | string | — | `ACTIVE`, `INACTIVE`, or `ALL` |
| `page` | integer | 1 | Page number (≥ 1) |
| `limit` | integer | 10 | Items per page (1–100) |

**Response (200):** Returns `{ data: [...], meta: { total, page, limit, totalPages } }`.

> **Note:** The pagination wrapper for permissions uses `meta` instead of `pagination` (unlike employees and admin registrations).

### 8.3 Get Permission Details

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/permissions/:id` |
| **Auth** | Bearer (ORG_ADMIN) |

Returns the permission with its operations and a list of assigned employees.

### 8.4 Update Permission

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/permissions/:id` |
| **Auth** | Bearer (ORG_ADMIN) |

Same fields as create, all optional. If `operations` is provided, it replaces all existing operations.

### 8.5 Activate Permission

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/permissions/:id/activate` |
| **Auth** | Bearer (ORG_ADMIN) |

### 8.6 Deactivate Permission

| | |
|---|---|
| **Method** | `PATCH` |
| **Path** | `/api/permissions/:id/deactivate` |
| **Auth** | Bearer (ORG_ADMIN) |

### 8.7 Delete Permission

| | |
|---|---|
| **Method** | `DELETE` |
| **Path** | `/api/permissions/:id` |
| **Auth** | Bearer (ORG_ADMIN) |

Cannot delete if the permission is currently assigned to employees. Unassign first.

---

## 9. Data Entries (ESG KPI)

### 9.1 Create Data Entry

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/data-entries` |
| **Auth** | Bearer |
| **Permission** | `DATA_ENTRY` |

**Request Body:**

```json
{
  "dataItemId": "data-item-uuid",
  "periodKey": "2026-01",
  "value": "1250.50",
  "notes": "Monthly electricity consumption",
  "dataCollectorId": "employee-uuid"
}
```

| Field | Type | Required | Validation |
|-------|------|----------|------------|
| `dataItemId` | UUID | Yes | Must be an active data item in the user's organization. Obtained from `GET /api/data-management/departments/:departmentId/items` |
| `periodKey` | string | Yes | Format depends on the data item's frequency: `YYYY-MM` (monthly), `YYYY-Q1` to `YYYY-Q4` (quarterly), `YYYY` (annual) |
| `value` | string | Yes | Numeric string with up to 14 integer digits and 6 decimal places (e.g., `"1250.50"`) |
| `notes` | string | No | Max 5000 chars |
| `dataCollectorId` | UUID | No | Active employee in the KPI's department. If omitted, defaults to the current user. ORG_MEMBER can only set themselves |

**Response (200):**

```json
{
  "message": "ESG data entry created successfully",
  "data": {
    "id": "entry-uuid",
    "organizationId": "org-uuid",
    "departmentId": "dept-uuid",
    "dataItemId": "item-uuid",
    "periodKey": "2026-01",
    "periodStart": "2026-01-01T00:00:00.000Z",
    "periodEnd": "2026-01-31T23:59:59.999Z",
    "value": "1250.5",
    "notes": "Monthly electricity consumption",
    "status": "DRAFT",
    "dataItem": {
      "id": "item-uuid",
      "code": "ENG_ELECTRICITY_CONSUMPTION",
      "name": "Total Electricity Consumption",
      "category": "ENVIRONMENTAL",
      "unit": "kWh",
      "frequency": "MONTHLY"
    },
    "department": { "id": "dept-uuid", "name": "Engineering" },
    "enteredBy": { "id": "user-uuid", "firstName": "Ahmed", "lastName": "Hassan", "email": "..." },
    "dataCollector": { "id": "user-uuid", "firstName": "Ahmed", "lastName": "Hassan", "email": "..." }
  }
}
```

**Key Errors:**

| Status | Message |
|--------|---------|
| 404 | `KPI Data Item not found` |
| 400 | `Monthly KPI requires periodKey in YYYY-MM format` |
| 403 | `Employees can only record themselves as the data collector` |
| 403 | `You cannot access data from another department` |
| 409 | `A data entry already exists for this KPI and reporting period` |

### 9.2 List Data Entries

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-entries` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

**Query Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `departmentId` | UUID | Filter by department |
| `dataItemId` | UUID | Filter by specific KPI data item |
| `periodKey` | string | Filter by period (e.g., `2026-01`, `2026-Q1`, `2026`) |
| `status` | string | `DRAFT` or `SUBMITTED` |

> **Access control:** ORG_MEMBER can only see entries in their own department. ORG_ADMIN can see all departments.

**Response (200):** `{ data: [...], meta: { total } }`

### 9.3 Get Data Entry Details

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-entries/:id` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

| Param | Type | Source |
|-------|------|--------|
| `id` | UUID | Data entry ID from `GET /api/data-entries` → `data[].id` |

### 9.4 Upload Supporting Document

| | |
|---|---|
| **Method** | `POST` |
| **Path** | `/api/data-entries/:id/documents` |
| **Auth** | Bearer |
| **Permission** | `FILE_UPLOAD` |
| **Content-Type** | `multipart/form-data` |

| Param | Type | Description |
|-------|------|-------------|
| `id` (path) | UUID | Data entry ID |
| `file` (form field) | file | Max 25 MB. Allowed types: PDF, XLSX, XLS, CSV, DOCX, JPEG, PNG |

**Response (200):**

```json
{
  "message": "Supporting document uploaded successfully",
  "data": {
    "id": "doc-uuid",
    "originalFileName": "evidence.pdf",
    "mimeType": "application/pdf",
    "sizeBytes": 102400,
    "scanStatus": "CLEAN",
    "createdAt": "2026-11-15T10:30:00.000Z"
  }
}
```

### 9.5 List Data Entry Documents

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-entries/:id/documents` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

Returns only documents with `scanStatus: "CLEAN"`.

### 9.6 Get Evidence Document Access URL

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-entries/documents/:documentId/access` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

| Param | Type | Source |
|-------|------|--------|
| `documentId` (path) | UUID | From `GET /api/data-entries/:id/documents` → `data[].id` |
| `mode` (query) | string | `view` (default) or `download` |

Returns a temporary Cloudinary URL that expires after **5 minutes**.

---

## 10. Data Management

Dashboard and overview endpoints for ESG data tracking.

### 10.1 Get Overview

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-management/overview` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

**Query Parameters:**

| Param | Type | Default | Description |
|-------|------|---------|-------------|
| `year` | string | Current year | Reporting year in `YYYY` format (2000–2100) |

> **Access:** ORG_ADMIN sees all departments. ORG_MEMBER sees only their assigned department.

**Response (200):**

```json
{
  "message": "Data management overview retrieved successfully",
  "data": {
    "reportingYear": 2026,
    "summary": {
      "totalDepartments": 11,
      "totalDataItems": 110,
      "completedData": 15,
      "inProgressData": 30,
      "missingData": 65,
      "overallCompletionPercentage": 13.6
    },
    "departments": [
      {
        "id": "dept-uuid",
        "name": "HR",
        "description": "People, workforce information and employee development.",
        "totalDataItems": 22,
        "completedData": 5,
        "inProgressData": 8,
        "missingData": 9,
        "completionPercentage": 22.7,
        "status": "IN_PROGRESS"
      }
    ]
  }
}
```

**Department statuses:** `COMPLETE`, `IN_PROGRESS`, `NOT_STARTED`

### 10.2 Get Department Details

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-management/departments/:departmentId` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

| Param | Type | Source |
|-------|------|--------|
| `departmentId` | UUID | From `GET /api/data-management/overview` → `departments[].id` or `GET /api/departments` |
| `year` (query) | string | Optional. `YYYY` format |

Returns department statistics and the first page (10 items) of KPI data items with their completion status.

### 10.3 Get Department Data Items (Paginated)

| | |
|---|---|
| **Method** | `GET` |
| **Path** | `/api/data-management/departments/:departmentId/items` |
| **Auth** | Bearer |
| **Permission** | `VIEW` |

**Query Parameters:**

| Param | Type | Description |
|-------|------|-------------|
| `year` | string | Reporting year (`YYYY`) |
| `search` | string | Search by name, code, or description |
| `category` | string | `ENVIRONMENTAL`, `SOCIAL`, or `GOVERNANCE` |
| `frequency` | string | `MONTHLY`, `QUARTERLY`, or `ANNUAL` |
| `status` | string | `COMPLETE`, `IN_PROGRESS`, or `MISSING` |
| `page` | string | Page number |
| `limit` | string | Items per page (1–100) |

**Response (200):**

```json
{
  "message": "Department data items retrieved successfully",
  "data": {
    "reportingYear": 2026,
    "department": { "id": "dept-uuid", "name": "HR" },
    "items": [
      {
        "id": "item-uuid",
        "code": "HR_HUMAN_RIGHTS_INCIDENTS",
        "name": "Human Rights Incidents",
        "description": "Number of recorded incidents...",
        "category": "SOCIAL",
        "unit": "Incidents",
        "frequency": "MONTHLY",
        "departmentId": "dept-uuid",
        "status": "IN_PROGRESS",
        "expectedPeriods": 12,
        "recordedPeriods": 3,
        "submittedPeriods": 1,
        "completionPercentage": 8.3
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "totalItems": 22,
      "totalPages": 3,
      "hasNextPage": true,
      "hasPreviousPage": false
    },
    "filters": { "search": null, "category": null, "frequency": null, "status": null }
  }
}
```

**IDs:** Each item's `id` is the `dataItemId` needed to create a data entry (`POST /api/data-entries`).
