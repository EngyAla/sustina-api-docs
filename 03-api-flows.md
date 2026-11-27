# API Flows

This document describes multi-step API workflows that Flutter developers need to implement. Each flow shows the correct sequence of API calls, what data to save, and which IDs feed into the next step.

---

## 1. Organization Registration Flow

The user registers a new organization and waits for admin approval before logging in.

```mermaid
flowchart TD
    A["GET /api/sectors"] -->|Save sectorId| B["GET /api/sectors/:sectorId/industries"]
    B -->|Save industryId| C["GET /api/industries/:industryId/sub-industries"]
    C -->|Save subIndustryId| D["POST /api/registration/organizations"]
    D -->|Status: PENDING| E["Wait for SUPER_ADMIN approval"]
    E -->|Email notification sent| F["POST /api/auth/login"]
```

**Step-by-step:**

| Step | Endpoint | Save from Response | Needed for Next Step |
|------|----------|--------------------|---------------------|
| 1 | `GET /api/sectors` | `id` → `sectorId` | Step 2 path param |
| 2 | `GET /api/sectors/:sectorId/industries` | `id` → `industryId` | Step 3 path param |
| 3 | `GET /api/industries/:industryId/sub-industries` | `id` → `subIndustryId` | Step 4 request body |
| 4 | `POST /api/registration/organizations` | `registration.referenceCode`, `registration.status` | Display to user |
| 5 | Wait | Approval email arrives | — |
| 6 | `POST /api/auth/login` | `accessToken`, `sustina_refresh` cookie | All authenticated requests |

**Notes:**

- Step 4 requires `multipart/form-data` with a PDF file (max 25 MB).
- The organization and admin user are created with `PENDING` status. Login will fail until a SUPER_ADMIN approves the registration.
- Steps 1–3 are public endpoints (no authentication required).
- The user should be shown the `referenceCode` (e.g., `SUS-REG-2026-257AAC63`) for tracking purposes.

---

## 2. Login and Token Refresh Flow

```mermaid
flowchart TD
    A["POST /api/auth/login"] -->|Store accessToken in memory| B["Make API request with Bearer token"]
    B -->|200 OK| C["Process response"]
    B -->|401 Unauthorized| D["POST /api/auth/refresh"]
    D -->|200 OK: new accessToken| E["Retry original request"]
    D -->|401 Unauthorized| F["Redirect to login screen"]
    E -->|200 OK| C
```

**Step-by-step:**

| Step | Action | Details |
|------|--------|---------|
| 1 | `POST /api/auth/login` | Send `email` + `password`. Save `accessToken` from response body. The `sustina_refresh` cookie is automatically stored by the cookie jar. |
| 2 | Make authenticated requests | Send `Authorization: Bearer <accessToken>` header. |
| 3 | On 401 response | Call `POST /api/auth/refresh`. No request body needed — the cookie is sent automatically. |
| 4 | On refresh success | Save the new `accessToken`. Retry the original request. The cookie jar updates the `sustina_refresh` cookie automatically (token rotation). |
| 5 | On refresh failure (401) | Clear stored access token. Redirect user to the login screen. |

**Important:**

- The `accessToken` expires after **15 minutes** (default).
- The `sustina_refresh` cookie expires after **7 days** (default).
- Never try to read, store, or send the refresh token manually — it is an HTTP-only cookie.
- After login, also save `user.id`, `user.role`, `user.organizationId`, and `user.organization` for UI logic.

---

## 3. Password Reset Flow

```mermaid
flowchart TD
    A["POST /api/auth/forgot-password"] -->|OTP sent to email| B["User enters OTP"]
    B --> C["POST /api/auth/reset-password"]
    C -->|All sessions revoked| D["POST /api/auth/login"]
```

| Step | Endpoint | Request Body | Notes |
|------|----------|-------------|-------|
| 1 | `POST /api/auth/forgot-password` | `{ "email": "user@example.com" }` | Always returns 200 (does not reveal if email exists). OTP sent to email. |
| 2 | Collect OTP from user | — | 6-digit code. Expires after **10 minutes**. Max **5 attempts**. |
| 3 | `POST /api/auth/reset-password` | `{ "email", "otp", "newPassword" }` | On success, all existing sessions are revoked. |
| 4 | `POST /api/auth/login` | `{ "email", "password" }` | User logs in with the new password. |

**Important:** The `newPassword` must follow the same rules as registration passwords (12–128 chars, uppercase, lowercase, number, special character).

---

## 4. Employee Onboarding Flow

An ORG_ADMIN creates a permission bundle, then creates an employee with that permission. The employee receives an invitation email and sets their password.

```mermaid
flowchart TD
    A["POST /api/permissions"] -->|Save permissionId| B["GET /api/departments"]
    B -->|Save departmentId| C["POST /api/employees"]
    C -->|Invitation email sent| D["Employee clicks email link"]
    D --> E["POST /api/employees/accept-invitation"]
    E --> F["POST /api/auth/login"]
```

| Step | Endpoint | Auth | Save from Response | Needed for |
|------|----------|------|--------------------|------------|
| 1 | `POST /api/permissions` | ORG_ADMIN | `data.id` → `permissionId` | Step 3 body (`permissionIds`) |
| 2 | `GET /api/departments` | ORG_ADMIN | `departments[].id` → `departmentId` | Step 3 body (`departmentId`) |
| 3 | `POST /api/employees` | ORG_ADMIN | `employee.id`, `invitation.expiresAt` | Display in UI |
| 4 | Employee receives email | — | Invitation `token` from email link | Step 5 body |
| 5 | `POST /api/employees/accept-invitation` | None | — | — |
| 6 | `POST /api/auth/login` | None | `accessToken` | Authenticated requests |

**Notes:**

- Steps 1 and 2 can be done in any order (they are independent).
- If permission bundles already exist, skip step 1 and use `GET /api/permissions` to list existing ones.
- The invitation token is in the email link (not returned in the API response for security reasons).
- The invitation expires after **24 hours** (initial creation) or the configured `EMPLOYEE_INVITATION_EXPIRES_HOURS` (resend).
- If the email fails to send, the employee is still created. Use `POST /api/employees/:id/resend-invitation` to retry.

---

## 5. ESG Data Collection Flow

This is the primary data entry workflow. The user navigates through the data management overview to find KPI items, then creates data entries and uploads supporting documents.

```mermaid
flowchart TD
    A["GET /api/data-management/overview"] -->|Save departmentId| B["GET /api/data-management/departments/:departmentId/items"]
    B -->|Save dataItemId| C["POST /api/data-entries"]
    C -->|Save dataEntryId| D["POST /api/data-entries/:id/documents"]
    D --> E["GET /api/data-entries/:id/documents"]
    E -->|Save documentId| F["GET /api/data-entries/documents/:documentId/access"]
```

| Step | Endpoint | Permission | Save from Response | Purpose |
|------|----------|------------|--------------------|---------|
| 1 | `GET /api/data-management/overview` | VIEW | `departments[].id` → `departmentId` | Browse departments and see completion status |
| 2 | `GET /api/data-management/departments/:departmentId/items` | VIEW | `items[].id` → `dataItemId` | Find specific KPI to report on |
| 3 | `POST /api/data-entries` | DATA_ENTRY | `data.id` → `dataEntryId` | Create the data entry |
| 4 | `POST /api/data-entries/:id/documents` | FILE_UPLOAD | `data.id` → `documentId` | Upload evidence (optional) |
| 5 | `GET /api/data-entries/:id/documents` | VIEW | `data[].id` → `documentId` | List uploaded documents |
| 6 | `GET /api/data-entries/documents/:documentId/access` | VIEW | `url`, `expiresAt` | Get temporary download URL |

**Key details:**

- **Step 1:** ORG_ADMIN sees all departments. ORG_MEMBER sees only their assigned department.
- **Step 2:** Each item includes `frequency` (MONTHLY, QUARTERLY, ANNUAL) which determines the required `periodKey` format.
- **Step 3:**
  - `dataItemId` — from step 2.
  - `periodKey` — format depends on the data item's frequency: `2026-01` (monthly), `2026-Q1` (quarterly), `2026` (annual).
  - `value` — a numeric string (e.g., `"1250.50"`), not a number.
  - `dataCollectorId` — optional. ORG_MEMBER can only set this to their own user ID.
  - A data entry is unique per `(dataItemId + periodKey)`. Duplicates return 409.
- **Step 4:** `multipart/form-data` with field name `file`. Max 25 MB. Allowed types: PDF, XLSX, XLS, CSV, DOCX, JPEG, PNG.
- **Step 6:** The URL expires after **5 minutes**. Only documents with `scanStatus: "CLEAN"` are accessible.

---

## 6. Admin Registration Review Flow

A SUPER_ADMIN reviews and approves or rejects organization registrations.

```mermaid
flowchart TD
    A["GET /api/admin/registrations"] -->|Save referenceCode| B["GET /api/admin/registrations/:referenceCode"]
    B -->|Save documentId| C["GET /api/admin/registrations/:referenceCode/documents/:documentId/access"]
    C -->|View document| D{Decision}
    D -->|Approve| E["PATCH /api/admin/registrations/:referenceCode/approve"]
    D -->|Reject| F["PATCH /api/admin/registrations/:referenceCode/reject"]
```

| Step | Endpoint | Save from Response |
|------|----------|--------------------|
| 1 | `GET /api/admin/registrations` | `data[].referenceCode`, `data[].documents[].id` |
| 2 | `GET /api/admin/registrations/:referenceCode` | Full registration details, `documents[].id` |
| 3 | `GET .../documents/:documentId/access` | `access.url` (temporary, expires in 5 min) |
| 4a | `PATCH .../approve` | No body. All documents must have `scanStatus: "CLEAN"`. |
| 4b | `PATCH .../reject` | Body: `{ "reason": "..." }` (10–1000 chars required). |

**Notes:**

- Use `?status=PENDING` on step 1 to filter only unreviewed registrations.
- The `referenceCode` is a string like `SUS-REG-2026-257AAC63` (not a UUID).
- After approval, the organization and admin user become `ACTIVE` and can log in.
- An email notification is sent to the registrant on both approval and rejection.

---

## 7. Employee Management Flow

An ORG_ADMIN manages employees (view, update, deactivate, activate, delete, resend invitations).

| Action | Endpoint | Prerequisites |
|--------|----------|--------------|
| List employees | `GET /api/employees` | — |
| View details | `GET /api/employees/:id` | `id` from list |
| Update | `PATCH /api/employees/:id` | `id` from list. `departmentId` from `GET /api/departments`. `permissionIds` from `GET /api/permissions`. |
| Deactivate | `PATCH /api/employees/:id/deactivate` | Employee must be `ACTIVE` |
| Activate | `PATCH /api/employees/:id/activate` | Employee must be `SUSPENDED` and have a password set |
| Delete | `DELETE /api/employees/:id` | Soft delete. Sets status to `SUSPENDED`, revokes sessions. |
| Resend invitation | `POST /api/employees/:id/resend-invitation` | Employee must be `PENDING` and not have a password set |

**Important about permission updates:**

When updating an employee's `permissionIds`, the new list **replaces all existing assignments**. To add a permission, send the full list (existing + new). To remove one, send the list without it. Sending an empty array removes all permissions.

---

## 8. Permission Management Flow

An ORG_ADMIN creates and manages custom permission bundles before assigning them to employees.

| Action | Endpoint | Notes |
|--------|----------|-------|
| Create | `POST /api/permissions` | `operations` must include `VIEW`. Name is unique per organization. |
| List | `GET /api/permissions` | Supports `?search=`, `?status=ACTIVE`, pagination |
| View details | `GET /api/permissions/:id` | Includes list of assigned employees |
| Update | `PATCH /api/permissions/:id` | If `operations` is provided, it replaces all existing operations |
| Activate | `PATCH /api/permissions/:id/activate` | Only for inactive permissions |
| Deactivate | `PATCH /api/permissions/:id/deactivate` | Only for active permissions |
| Delete | `DELETE /api/permissions/:id` | Cannot delete if assigned to any employees |

**Typical sequence:**

1. `POST /api/permissions` → create a permission bundle (e.g., "ESG Data Contributor" with `VIEW`, `DATA_ENTRY`, `FILE_UPLOAD`).
2. `POST /api/employees` → assign the `permissionId` in the `permissionIds` array.
3. Later, `PATCH /api/permissions/:id` → update operations if needed (affects all assigned employees).
