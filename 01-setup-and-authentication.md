# Setup and Authentication

## Environment Setup

### Base URL

```
http://13.63.48.17/api
```

All endpoints use the `/api` prefix. The backend listens on port `3000` by default (configurable via the `PORT` environment variable).

### Required Headers

| Header | Value | When |
|--------|-------|------|
| `Content-Type` | `application/json` | All JSON requests |
| `Content-Type` | `multipart/form-data` | File upload requests |
| `Authorization` | `Bearer <accessToken>` | Authenticated endpoints |

### CORS

The backend has CORS enabled with `credentials: true`. Flutter HTTP clients must include credentials (cookies) in requests.

---

## Authentication

### User Roles

| Role | Description |
|------|-------------|
| `SUPER_ADMIN` | Platform administrator. Not tied to any organization. |
| `ORG_ADMIN` | Organization administrator. Manages employees, permissions. |
| `ORG_MEMBER` | Organization employee. Access determined by assigned permissions. |

### Login

**`POST /api/auth/login`**

```json
{
  "email": "user@example.com",
  "password": "YourStrongPassword@123"
}
```

**Success Response (200):**

```json
{
  "message": "Login successful",
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "tokenType": "Bearer",
  "expiresIn": "15m",
  "user": {
    "id": "13de5a4e-9431-4ece-a40d-fbc99ebdb00a",
    "email": "user@example.com",
    "role": "ORG_ADMIN",
    "status": "ACTIVE",
    "organizationId": "7c7d7bbb-559b-4641-80ac-b598243c53e2",
    "organization": {
      "id": "7c7d7bbb-559b-4641-80ac-b598243c53e2",
      "legalName": "Nile Sustainable Industries",
      "status": "ACTIVE"
    }
  }
}
```

> **Important:** The `accessToken` is returned in the JSON body. The `refreshToken` is **NOT** returned in the JSON body — it is set as an **HTTP-only cookie** named `sustina_refresh`.

### Access Token

- Sent in the JSON response body on login and refresh.
- Format: JWT (Bearer token).
- Default expiration: **15 minutes** (configurable via `JWT_ACCESS_EXPIRES_IN`).
- Must be sent in the `Authorization` header: `Bearer <accessToken>`.

**JWT Payload claims:**

| Claim | Description |
|-------|-------------|
| `sub` | User ID (UUID) |
| `email` | User email |
| `role` | `SUPER_ADMIN`, `ORG_ADMIN`, or `ORG_MEMBER` |
| `organizationId` | Organization UUID (null for SUPER_ADMIN) |

### Refresh Token (Cookie)

The refresh token is managed entirely via HTTP cookies. **Flutter does not receive or send the refresh token as a JSON field.**

**Cookie Details:**

| Property | Value |
|----------|-------|
| Name | `sustina_refresh` |
| `httpOnly` | `true` — JavaScript/Dart cannot read this cookie |
| `secure` | `true` in production, `false` in development |
| `sameSite` | `lax` |
| `path` | `/api/auth` — only sent to auth endpoints |
| `maxAge` | 7 days (default, configurable via `REFRESH_TOKEN_EXPIRES_DAYS`) |

**What this means for Flutter:**

- Use an HTTP client that supports cookie storage (e.g., `dio` with `dio_cookie_manager`).
- After login, the cookie is automatically stored by the cookie jar.
- On refresh/logout, the cookie is automatically sent to `/api/auth/*` endpoints.
- You do **NOT** need to extract, store, or manually send the refresh token.

### Refresh Token Flow

**`POST /api/auth/refresh`**

- No request body needed.
- The `sustina_refresh` cookie is automatically sent by the HTTP client.
- The backend rotates the refresh token (old token is revoked, new token is set as a cookie).

**Success Response (200):**

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "tokenType": "Bearer",
  "expiresIn": "15m"
}
```

The response also sets a new `sustina_refresh` cookie (rotation).

### Logout

**`POST /api/auth/logout`**

- No request body needed.
- The `sustina_refresh` cookie is sent automatically.
- The backend revokes the refresh session and clears the cookie.

**Success Response (200):**

```json
{
  "message": "Logged out successfully"
}
```

### Password Reset Flow

**Step 1: Request OTP**

**`POST /api/auth/forgot-password`**

```json
{
  "email": "user@example.com"
}
```

Response (always 200 — does not reveal whether the email exists):

```json
{
  "message": "If an account exists with this email, a password reset code will be sent."
}
```

A 6-digit OTP is sent to the user's email. It expires after **10 minutes**. Maximum **5 attempts** per OTP.

**Step 2: Reset Password**

**`POST /api/auth/reset-password`**

```json
{
  "email": "user@example.com",
  "otp": "123456",
  "newPassword": "NewStrongPassword@123"
}
```

**Success Response (200):**

```json
{
  "message": "Password reset successfully. Please log in using your new password."
}
```

After a successful reset, all existing refresh sessions are revoked. The user must log in again.

### Get Current User Profile

**`GET /api/auth/me`**

Requires: `Authorization: Bearer <accessToken>`

**Success Response (200):**

```json
{
  "user": {
    "id": "13de5a4e-9431-4ece-a40d-fbc99ebdb00a",
    "email": "super_admin@sustina.com",
    "role": "SUPER_ADMIN",
    "organizationId": null,
    "organization": null
  }
}
```

---

## Which Endpoints Require Authentication?

| Module | Auth Required | Role Restriction |
|--------|---------------|------------------|
| Classification (sectors, industries) | **No** | — |
| Registration | **No** | — |
| Auth (login, forgot/reset password) | **No** | — |
| Auth (me) | **Yes** | Any authenticated user |
| Auth (refresh, logout) | Cookie only | — |
| Employee invitation acceptance | **No** | — |
| Admin registrations | **Yes** | `SUPER_ADMIN` only |
| Organizations | **Yes** | `ORG_ADMIN` or `ORG_MEMBER` with `VIEW` permission |
| Departments | **Yes** | `ORG_ADMIN` or `ORG_MEMBER` with `VIEW` permission |
| Employees | **Yes** | `ORG_ADMIN` only |
| Permissions | **Yes** | `ORG_ADMIN` only |
| Data Entries | **Yes** | `ORG_ADMIN` or `ORG_MEMBER` with specific permissions |
| Data Management | **Yes** | `ORG_ADMIN` or `ORG_MEMBER` with `VIEW` permission |

---

## Handling Unauthorized Responses

When a request fails authentication or authorization, expect:

**401 Unauthorized** — Token missing, expired, or invalid:

```json
{
  "message": "Unauthorized",
  "statusCode": 401
}
```

**403 Forbidden** — Authenticated but insufficient role or permissions:

```json
{
  "message": "Only organization administrators can manage employees",
  "error": "Forbidden",
  "statusCode": 403
}
```

**Flutter action on 401:**

1. Attempt a token refresh (`POST /api/auth/refresh`).
2. If refresh succeeds, retry the original request with the new access token.
3. If refresh fails (401), redirect the user to the login screen.
