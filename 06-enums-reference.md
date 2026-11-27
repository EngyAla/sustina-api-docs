# Enums Reference

This document lists every enum used in the SUSTINA backend API, organized by functional category. Each section explains the enum values, where they appear in API requests and responses, and what Flutter developers need to know.

All enum values are **case-sensitive**. Send and compare them exactly as documented.

---

## 1. User and Authentication

### UserRole

Defines the role of a user in the system. Determines which endpoints and data the user can access.

| Value | Meaning |
|-------|---------|
| `SUPER_ADMIN` | Platform administrator. Not tied to any organization. Manages registration approvals. |
| `ORG_ADMIN` | Organization administrator. Manages employees, permissions, and all organization data. Bypasses permission checks. |
| `ORG_MEMBER` | Organization employee. Access is restricted to their assigned department and granted permissions. |

**API Usage:**

- **Response:** Returned in login (`user.role`), profile (`user.role`), and employee listing responses.
- **Request:** Not sent directly by Flutter. The role is set by the backend during registration (`ORG_ADMIN`) or employee creation (`ORG_MEMBER`).

**Flutter Notes:** Use the role from the login response to control UI navigation and feature visibility. `ORG_ADMIN` sees all departments and management screens. `ORG_MEMBER` sees only their assigned department.

---

### UserStatus

Represents the current state of a user account.

| Value | Meaning |
|-------|---------|
| `PENDING` | Account created but not yet activated. Cannot log in. |
| `ACTIVE` | Account is active. Can log in and use the system. |
| `SUSPENDED` | Account has been deactivated by an admin. Cannot log in. |

**API Usage:**

- **Response:** Returned in login (`user.status`), profile, and employee listing responses.
- **Request (query):** Accepted as a filter in `GET /api/employees?status=PENDING`. Validated with `@IsEnum(UserStatus)`, so only the exact values above are accepted.

**Flutter Notes:** Use for filtering employee lists. When creating employees, they start as `PENDING` and become `ACTIVE` after accepting the invitation.

**State transitions:**

```
PENDING → ACTIVE (invitation accepted or registration approved)
ACTIVE → SUSPENDED (admin deactivates)
SUSPENDED → ACTIVE (admin reactivates — only if password is set)
```

---

## 2. Organization

### OrganizationStatus

Represents the current state of an organization.

| Value | Meaning |
|-------|---------|
| `PENDING` | Registration submitted, awaiting SUPER_ADMIN review. |
| `ACTIVE` | Registration approved. Users can log in and operate. |
| `REJECTED` | Registration was rejected by a SUPER_ADMIN. |
| `SUSPENDED` | Organization has been suspended. Users cannot log in. |

**API Usage:**

- **Response:** Returned in login (`user.organization.status`), organization details, and registration listing responses.
- **Request:** Not sent directly by Flutter. Status is managed by the backend during registration review.

**Flutter Notes:** After registration, the organization is `PENDING`. The user cannot log in until a SUPER_ADMIN approves it (→ `ACTIVE`). Display the organization status in the UI for context. If the login response includes a non-`ACTIVE` organization, the backend will reject the login with 401.

---

## 3. Registration

### RegistrationRequestStatus

Represents the review state of an organization registration request.

| Value | Meaning |
|-------|---------|
| `PENDING` | Submitted and awaiting review. |
| `APPROVED` | Approved by a SUPER_ADMIN. Organization and admin user are now `ACTIVE`. |
| `REJECTED` | Rejected by a SUPER_ADMIN. A rejection reason is provided. |

**API Usage:**

- **Response:** Returned in registration submission (`registration.status`), and admin registration listing/details.
- **Request (query):** Accepted as a filter in `GET /api/admin/registrations?status=PENDING`. Validated with `@IsIn(['PENDING', 'APPROVED', 'REJECTED'])`.

**Flutter Notes:** Only relevant for SUPER_ADMIN screens. Use as a filter when listing registrations. The status transitions are one-way: `PENDING` → `APPROVED` or `PENDING` → `REJECTED`. Once reviewed, a registration cannot be changed.

---

## 4. Documents

### DocumentScanStatus

Represents the malware scan result of an uploaded document (both verification documents and ESG evidence).

| Value | Meaning |
|-------|---------|
| `PENDING` | File has been uploaded but scanning is not yet complete. |
| `CLEAN` | File passed the malware scan. Can be accessed. |
| `INFECTED` | Malware was detected. File cannot be accessed. |
| `FAILED` | The scanning process failed. File cannot be accessed. |

**API Usage:**

- **Response:** Returned in document objects within registration details, data entry documents, and document listings.
- **Request:** Not sent by Flutter.

**Flutter Notes:**

- Only documents with `CLEAN` status can be accessed via the document access URL endpoints.
- Documents with `INFECTED` or `FAILED` status will return a 409 error if you request their access URL.
- The ESG evidence document listing endpoint (`GET /api/data-entries/:id/documents`) already filters to only return `CLEAN` documents.
- Registration document listings include all statuses — check `scanStatus` before showing download options.

> **Important:** When a file is detected as `INFECTED` during upload, the backend throws a 422 error immediately and the document is not stored. The `INFECTED` status in the database applies to cases where scanning happens asynchronously.

---

### SupportingDocumentType

Categorizes the type of a supporting document attached to a data entry.

| Value | Meaning |
|-------|---------|
| `EVIDENCE` | Evidence document supporting a data entry (default). |
| `OTHER` | Other type of supporting document. |

**API Usage:**

- **Response:** Stored in the database on `SupportingDocument.documentType`, but this field is **not currently included** in any API response `select` clause.
- **Request:** Not sent by Flutter. The backend defaults to `EVIDENCE` when creating supporting documents.

**Flutter Notes:** This enum exists in the Prisma schema but is not exposed through any current API endpoint. Flutter developers do not need to handle it. Documented here for completeness.

---

## 5. Permissions

### EmployeePermissionType

Defines the available operations that can be included in a permission bundle and assigned to employees.

| Value | Meaning |
|-------|---------|
| `VIEW` | Read access to data. **Required** in every permission — cannot be omitted. |
| `DATA_ENTRY` | Can create ESG data entries. |
| `FILE_UPLOAD` | Can upload supporting evidence documents. |
| `EDIT` | Can edit records. |
| `DELETE` | Can delete records. |

**API Usage:**

- **Request:** Sent as the `operations` array when creating or updating permissions (`POST /api/permissions`, `PATCH /api/permissions/:id`). Validated with `@IsEnum(EmployeePermissionType, { each: true })` and `@ArrayContains([VIEW])`.
- **Response:** Returned in permission details and employee permission listings as `operations[]` (array of strings).

**Flutter Notes:**

- Always include `VIEW` in the `operations` array — the backend enforces this with a validation rule.
- When updating a permission's `operations`, send the **complete desired list** — it replaces all existing operations.
- These values control which endpoints an `ORG_MEMBER` can access. For example, `DATA_ENTRY` is required to call `POST /api/data-entries`, and `FILE_UPLOAD` is required for `POST /api/data-entries/:id/documents`.
- `ORG_ADMIN` bypasses all permission checks and does not need these operations assigned.

**Example request:**

```json
{
  "name": "ESG Data Contributor",
  "operations": ["VIEW", "DATA_ENTRY", "FILE_UPLOAD"]
}
```

---

### Permission Query Status (Inline)

This is not a Prisma enum but an inline validation constraint used for filtering permissions.

| Value | Meaning |
|-------|---------|
| `ACTIVE` | Show only active permissions. |
| `INACTIVE` | Show only inactive permissions. |
| `ALL` | Show all permissions regardless of status. |

**API Usage:**

- **Request (query):** `GET /api/permissions?status=ACTIVE`. Validated with `@IsIn(['ACTIVE', 'INACTIVE', 'ALL'])`.
- **Response:** Not returned as a field. Permissions have an `isActive` boolean field instead.

**Flutter Notes:** Use as a query parameter for filtering. If omitted, all permissions are returned (no default filter). Note that the actual permission object uses `isActive: true/false` (boolean), not this string enum.

---

## 6. ESG Data

### ESGCategory

Categorizes KPI data items into the three ESG pillars.

| Value | Meaning |
|-------|---------|
| `ENVIRONMENTAL` | Environmental metrics (e.g., electricity consumption, emissions, waste). |
| `SOCIAL` | Social metrics (e.g., workforce diversity, safety incidents, training hours). |
| `GOVERNANCE` | Governance metrics (e.g., compliance, audit findings, board composition). |

**API Usage:**

- **Response:** Returned in data item objects (`dataItem.category`) within data management and data entry responses.
- **Request (query):** Accepted as a filter in `GET /api/data-management/departments/:departmentId/items?category=ENVIRONMENTAL`. Validated against the `ESGCategory` enum values.

**Flutter Notes:** Use for filtering and grouping KPI data items in the UI. The value is always uppercase. Each data item belongs to exactly one ESG category.

---

### DataFrequency

Defines how often a KPI data item requires data entry.

| Value | Meaning | Period Key Format | Expected Periods per Year |
|-------|---------|-------------------|--------------------------|
| `MONTHLY` | Data must be entered every month. | `YYYY-MM` (e.g., `2026-01`) | 12 |
| `QUARTERLY` | Data must be entered every quarter. | `YYYY-Q[1-4]` (e.g., `2026-Q1`) | 4 |
| `ANNUAL` | Data must be entered once per year. | `YYYY` (e.g., `2026`) | 1 |

**API Usage:**

- **Response:** Returned in data item objects (`dataItem.frequency`) within data management and data entry responses.
- **Request (query):** Accepted as a filter in `GET /api/data-management/departments/:departmentId/items?frequency=MONTHLY`. Validated against the `DataFrequency` enum values.

**Flutter Notes:**

- The `frequency` determines the required `periodKey` format when creating a data entry. Using the wrong format returns a 400 error.
- Use the frequency to build the period picker UI (month selector, quarter selector, or year selector).
- The `expectedPeriods` in data management responses is derived from this enum (12 for monthly, 4 for quarterly, 1 for annual).

---

### DataEntryStatus

Represents the current state of an ESG data entry.

| Value | Meaning |
|-------|---------|
| `DRAFT` | Entry created but not yet submitted. Default status on creation. |
| `SUBMITTED` | Entry has been submitted for reporting. |

**API Usage:**

- **Response:** Returned in data entry objects (`data.status`).
- **Request (query):** Accepted as a filter in `GET /api/data-entries?status=DRAFT`. Validated with `@IsIn(['DRAFT', 'SUBMITTED'])`.

**Flutter Notes:** New data entries are always created as `DRAFT`. Use as a filter to show submitted vs. draft entries in the UI. The completion tracking in data management counts only `SUBMITTED` entries toward the completion percentage.

---

## 7. Data Management (Computed Statuses)

These are not Prisma enums but TypeScript types used in data management API responses. They are computed by the backend based on data entry completion.

### ItemCompletionStatus

Represents the data collection status of an individual KPI data item for a given year.

| Value | Meaning |
|-------|---------|
| `COMPLETE` | All expected periods have `SUBMITTED` entries. |
| `IN_PROGRESS` | At least one entry exists (draft or submitted), but not all periods are submitted. |
| `MISSING` | No data entries exist for this item in the given year. |

**API Usage:**

- **Response:** Returned as `status` in data item objects from `GET /api/data-management/departments/:departmentId` and `GET /api/data-management/departments/:departmentId/items`.
- **Request (query):** Accepted as a filter in `GET /api/data-management/departments/:departmentId/items?status=MISSING`. Validated against `['COMPLETE', 'IN_PROGRESS', 'MISSING']`.

**Flutter Notes:** Use to show completion indicators (e.g., green/yellow/red) next to each KPI item. The response also includes `expectedPeriods`, `recordedPeriods`, `submittedPeriods`, and `completionPercentage` for more detail.

---

### DepartmentStatus (Computed)

Represents the overall data collection status of a department for a given year. This is not a named type in the source code — it is computed inline by the service.

| Value | Meaning |
|-------|---------|
| `COMPLETE` | All KPI items in the department are complete. |
| `IN_PROGRESS` | At least one KPI item has data, but not all are complete. |
| `NOT_STARTED` | No data has been entered for any KPI item, or the department has no items. |

**API Usage:**

- **Response:** Returned as `status` in department objects from `GET /api/data-management/overview`.
- **Request:** Not sent by Flutter.

**Flutter Notes:** Use to show department-level progress indicators in the overview dashboard. Note that this uses `NOT_STARTED` (not `MISSING`) — it differs from `ItemCompletionStatus`.

---

## 8. Document Access Mode (Inline)

This is not a Prisma enum but an inline validation constraint used as a query parameter.

| Value | Meaning |
|-------|---------|
| `view` | Returns a URL for viewing the document in the browser (inline display). |
| `download` | Returns a URL that triggers a file download. |

**API Usage:**

- **Request (query):** `GET /api/admin/registrations/:code/documents/:docId/access?mode=download` and `GET /api/data-entries/documents/:documentId/access?mode=view`. Validated with `@IsIn(['view', 'download'])`. Defaults to `view` if omitted.
- **Response:** Returned as `access.mode` in the document access response.

**Flutter Notes:** These values are **lowercase** (unlike most other enums). Default is `view`. Use `download` when the user explicitly wants to save the file.

---

## 9. Internal Enums (Not Needed by Flutter)

### MalwareScanStatus (Internal)

A TypeScript type alias used internally by the `MalwareScannerService`. It represents the result of the ClamAV malware scan during file upload.

| Value | Meaning |
|-------|---------|
| `CLEAN` | No malware detected. |
| `INFECTED` | Malware detected. Upload is rejected with 422. |

**API Usage:** Internal only. The malware scan runs during file upload. If the file is `INFECTED`, the upload endpoint returns a 422 error immediately. If `CLEAN`, the document is stored and the scan status is reflected in the `DocumentScanStatus` field of the document record.

**Flutter Notes:** Flutter does not send or receive this type directly. Handle the 422 error response from upload endpoints instead. See [04-errors-and-validation.md](./04-errors-and-validation.md) for the specific error messages.

> This is a subset of `DocumentScanStatus` (which also has `PENDING` and `FAILED`). `MalwareScanStatus` is used only at scan time; `DocumentScanStatus` is what the API returns in document objects.

---

## Quick Reference Table

| Enum | Source | Values | Send in Request? | Receive in Response? |
|------|--------|--------|-------------------|----------------------|
| `UserRole` | Prisma | `SUPER_ADMIN`, `ORG_ADMIN`, `ORG_MEMBER` | No | Yes |
| `UserStatus` | Prisma | `PENDING`, `ACTIVE`, `SUSPENDED` | Query filter only | Yes |
| `OrganizationStatus` | Prisma | `PENDING`, `ACTIVE`, `REJECTED`, `SUSPENDED` | No | Yes |
| `RegistrationRequestStatus` | Prisma | `PENDING`, `APPROVED`, `REJECTED` | Query filter only | Yes |
| `DocumentScanStatus` | Prisma | `PENDING`, `CLEAN`, `INFECTED`, `FAILED` | No | Yes |
| `SupportingDocumentType` | Prisma | `EVIDENCE`, `OTHER` | No | No (not exposed) |
| `EmployeePermissionType` | Prisma | `VIEW`, `DATA_ENTRY`, `FILE_UPLOAD`, `EDIT`, `DELETE` | Yes (request body) | Yes |
| `ESGCategory` | Prisma | `ENVIRONMENTAL`, `SOCIAL`, `GOVERNANCE` | Query filter only | Yes |
| `DataFrequency` | Prisma | `MONTHLY`, `QUARTERLY`, `ANNUAL` | Query filter only | Yes |
| `DataEntryStatus` | Prisma | `DRAFT`, `SUBMITTED` | Query filter only | Yes |
| `ItemCompletionStatus` | TypeScript | `COMPLETE`, `IN_PROGRESS`, `MISSING` | Query filter only | Yes |
| `DepartmentStatus` | Computed | `COMPLETE`, `IN_PROGRESS`, `NOT_STARTED` | No | Yes |
| `DocumentAccessMode` | Inline | `view`, `download` | Query param | Yes |
| `PermissionQueryStatus` | Inline | `ACTIVE`, `INACTIVE`, `ALL` | Query filter only | No |
| `MalwareScanStatus` | TypeScript | `CLEAN`, `INFECTED` | No | No (internal) |
