# Errors and Validation

## Error Response Structure

The backend returns errors in this format:

```json
{
  "message": "Error description",
  "error": "Error Type",
  "statusCode": 400
}
```

> **Important:** The `message` field can be a **string** or an **array of strings**. Validation errors (from class-validator) return an array. All other errors return a string.

**Validation error example (array):**

```json
{
  "message": [
    "email must be an email",
    "password must be longer than or equal to 12 characters"
  ],
  "error": "Bad Request",
  "statusCode": 400
}
```

**Business logic error example (string):**

```json
{
  "message": "This email is already registered",
  "error": "Conflict",
  "statusCode": 409
}
```

**Flutter handling:** Always check if `message` is a `String` or `List<String>` before displaying it.

```dart
// Minimal parsing example
final msg = errorBody['message'];
final String displayMessage;
if (msg is List) {
  displayMessage = msg.join('\n');
} else {
  displayMessage = msg.toString();
}
```

---

## HTTP Status Codes

| Status | Meaning | When |
|--------|---------|------|
| 200 | Success | Successful GET, PATCH, POST (some endpoints) |
| 201 | Created | Successful POST that creates a resource (registration, employee, data entry) |
| 400 | Bad Request | Validation failure, invalid input, business rule violation |
| 401 | Unauthorized | Missing/expired/invalid token, inactive account |
| 403 | Forbidden | Insufficient role or permissions |
| 404 | Not Found | Resource does not exist |
| 409 | Conflict | Duplicate record, already reviewed, already exists |
| 422 | Unprocessable Entity | Malware detected in uploaded file |
| 500 | Internal Server Error | Server-side failure (file upload, email sending, etc.) |

---

## Validation Errors (400)

The backend uses NestJS `ValidationPipe` with these settings:

- `whitelist: true` — Unknown properties are stripped.
- `forbidNonWhitelisted: true` — Sending unknown properties **causes a 400 error**.
- `transform: true` — Values are converted to their expected types.

### Common validation messages

**Registration:**

| Field | Rule | Message |
|-------|------|---------|
| `legalName` | 2–200 chars | `legalName must be longer than or equal to 2 characters` |
| `hqCountry` | 2–100 chars | `hqCountry must be longer than or equal to 2 characters` |
| `firstReportingYear` | 2000–2100 | `firstReportingYear must not be less than 2000` |
| `subIndustryId` | Valid UUID | `subIndustryId must be a UUID` |
| `email` | Valid email | `email must be an email` |
| `password` | 12–128 chars, pattern required | `password must match the pattern: must include uppercase, lowercase, number, and special character` |
| `confirmPassword` | Required | `confirmPassword should not be empty` |
| `termsAccepted` | Must be `true` | `termsAccepted must be equal to true` |

**Employee creation:**

| Field | Rule | Message |
|-------|------|---------|
| `firstName` | Non-empty, max 50 chars | `firstName should not be empty` |
| `lastName` | Non-empty, max 50 chars | `lastName should not be empty` |
| `email` | Valid email | `email must be an email` |
| `departmentId` | Valid UUID | `departmentId must be a UUID` |
| `permissionIds` | Non-empty UUID array, unique | `each value in permissionIds must be a UUID` |

**Employee update (all fields optional):**

| Field | Rule | Message |
|-------|------|---------|
| `firstName` | Max 100 chars | `firstName must be shorter than or equal to 100 characters` |
| `password` | 8–30 chars, letters + numbers | `password is too short` |

> **Discrepancy:** Employee update password validation (8 chars, letters + numbers) is weaker than registration/login (12 chars, uppercase + lowercase + number + special character). This is as implemented in the codebase.

**Permission creation:**

| Field | Rule | Message |
|-------|------|---------|
| `name` | Non-empty, max 100 chars | `name should not be empty` |
| `operations` | Non-empty array, must include `VIEW` | `operations must contain VIEW` |
| `operations[]` | Must be one of: VIEW, DATA_ENTRY, FILE_UPLOAD, EDIT, DELETE | `each value in operations must be one of the following values: VIEW, DATA_ENTRY, FILE_UPLOAD, EDIT, DELETE` |

**Data entry creation:**

| Field | Rule | Message |
|-------|------|---------|
| `dataItemId` | Valid UUID | `dataItemId must be a UUID` |
| `periodKey` | Non-empty string | `periodKey should not be empty` |
| `value` | Numeric string, up to 14.6 precision | `value must be a valid decimal number` |
| `notes` | Max 5000 chars | `notes must be shorter than or equal to 5000 characters` |
| `dataCollectorId` | Valid UUID (optional) | `dataCollectorId must be a UUID` |

**Non-whitelisted field error:**

If you send a field that the DTO does not expect:

```json
{
  "message": ["property unknownField should not exist"],
  "error": "Bad Request",
  "statusCode": 400
}
```

---

## Authentication Errors (401)

| Message | Cause |
|---------|-------|
| `Unauthorized` | No token provided or token is expired/invalid |
| `Invalid email or password` | Wrong email or password on login |
| `Please complete your account setup before logging in` | Employee hasn't accepted invitation yet |
| `Your account is not active` | User status is PENDING or SUSPENDED |
| `Your organization is not active` | Organization status is not ACTIVE |
| `User is not associated with an organization` | User has no organizationId |
| `Refresh token is required` | No `sustina_refresh` cookie sent with refresh request |
| `Invalid refresh session` | Refresh token is expired, revoked, or invalid |
| `Refresh session has already been used` | Token reuse detected (possible security issue) |
| `User account is not active` | Account deactivated between token issuance and refresh |
| `Organization is not active` | Organization deactivated since last login |

---

## Authorization Errors (403)

| Message | Cause |
|---------|-------|
| `Only organization administrators can manage employees` | Non-ORG_ADMIN trying to access employee endpoints |
| `Only administrators can manage permissions` | Non-ORG_ADMIN trying to access permission endpoints |
| `You do not have the required permission` | ORG_MEMBER without the needed operation (VIEW, DATA_ENTRY, etc.) |
| `Employees can only record themselves as the data collector` | ORG_MEMBER trying to set another user as `dataCollectorId` |
| `You cannot access data from another department` | ORG_MEMBER trying to access another department's data |
| `Employee is not assigned to a department` | ORG_MEMBER without a department trying to access data |
| `This role cannot access data management` | SUPER_ADMIN or other invalid role accessing data management |
| `You are not associated with an organization` | User without an organizationId accessing org resources |

---

## Not Found Errors (404)

| Message | Endpoint(s) |
|---------|-------------|
| `Sector not found` | `GET /api/sectors/:sectorId/industries` |
| `Industry not found` | `GET /api/industries/:industryId/sub-industries` |
| `Employee not found` | `GET/PATCH/DELETE /api/employees/:id` |
| `Registration request not found` | `GET/PATCH /api/admin/registrations/:referenceCode` |
| `Verification document not found` | `GET .../documents/:documentId/access` |
| `Permission not found.` | `GET/PATCH/DELETE /api/permissions/:id` |
| `KPI Data Item not found` | `POST /api/data-entries` |
| `Data entry not found` | `GET /api/data-entries/:id`, document upload/list |
| `Supporting document not found` | `GET /api/data-entries/documents/:documentId/access` |
| `Department not found` | Data management department endpoints |

---

## Conflict Errors (409)

| Message | Cause |
|---------|-------|
| `This email is already registered` | Registration or employee creation with duplicate email |
| `This registration request has already been reviewed` | Approving/rejecting an already reviewed registration |
| `Registration cannot be approved until all documents pass security scanning` | Documents still have PENDING or FAILED scan status |
| `A permission with this name already exists.` | Creating/updating permission with duplicate name in same org |
| `Cannot delete this permission because it is assigned to N employee(s). Reassign employees first.` | Deleting a permission still assigned to employees |
| `A data entry already exists for this KPI and reporting period` | Duplicate `(dataItemId + periodKey)` |
| `Account setup has already been completed` | Accepting an invitation for an account that already has a password |
| `This document is not available for access` | Document scan status is INFECTED or FAILED |

---

## File Upload Errors

**Registration document (verification PDF):**

| Status | Message | Cause |
|--------|---------|-------|
| 400 | `Verification document is required` | No file attached |
| 400 | `Only valid PDF documents are allowed` | File is not a valid PDF (checked by magic bytes, not extension) |
| 422 | `The uploaded document was rejected because malware was detected` | ClamAV flagged the file |
| 500 | `Failed to upload verification document` | Cloudinary upload failure |

**ESG evidence document:**

| Status | Message | Cause |
|--------|---------|-------|
| 400 | `Evidence file is required` | No file attached |
| 400 | `File size cannot exceed 25 MB` | File exceeds 25 MB |
| 400 | `Unsupported or invalid file type` | File type not in allowed list or magic bytes don't match |
| 422 | `The uploaded file was rejected because malware was detected` | ClamAV flagged the file |
| 500 | `Failed to upload ESG evidence document` | Cloudinary upload failure |

**Allowed evidence file types:** PDF, XLSX, XLS, CSV, DOCX, JPEG, PNG.

> **Note:** File type is validated by reading the file's magic bytes (binary signature), not by the file extension. Renaming a `.txt` file to `.pdf` will not work.

---

## Password Reset Errors

| Status | Message | Cause |
|--------|---------|-------|
| 400 | `Invalid or expired OTP` | Wrong OTP, expired OTP (>10 min), max attempts (5) exceeded, or email not found |

> The `Invalid or expired OTP` message is intentionally generic to prevent information leakage.

---

## Data Entry Specific Errors

| Status | Message | Cause |
|--------|---------|-------|
| 400 | `Monthly KPI requires periodKey in YYYY-MM format` | Wrong format for monthly frequency |
| 400 | `Quarterly KPI requires periodKey in YYYY-Q1 format` | Wrong format for quarterly frequency |
| 400 | `Annual KPI requires periodKey in YYYY format` | Wrong format for annual frequency |
| 400 | `Invalid month` | Month value outside 1–12 |
| 400 | `Unsupported KPI frequency` | Data item has an unexpected frequency value |
| 400 | `Data collector must be an active employee in the KPI department` | Specified `dataCollectorId` doesn't match requirements |
| 400 | `year must be in YYYY format` | Invalid year format in data management queries |

---

## Internal Server Errors (500)

These indicate backend failures, not client errors:

| Message | Cause |
|---------|-------|
| `Employee was created, but the invitation email could not be sent. Please resend the invitation.` | Email service failure during employee creation |
| `Failed to upload verification document` | Cloudinary failure |
| `Failed to upload ESG evidence document` | Cloudinary failure |
| `Failed to generate verification document access URL` | Cloudinary URL generation failure |
| `Failed to generate evidence document access URL` | Cloudinary URL generation failure |

**Flutter action:** Show a generic error message and suggest retrying. For the invitation email failure, the employee was still created — the ORG_ADMIN can use `POST /api/employees/:id/resend-invitation`.
