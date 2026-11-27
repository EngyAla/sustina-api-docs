# Flutter Integration Notes

Practical notes for integrating with the SUSTINA backend API using Flutter.

---

## Token Storage and Refresh

- **Access token:** Store in memory (a variable or state management). It expires after **15 minutes**. Do not persist to disk unless using secure storage (e.g., `flutter_secure_storage`).
- **Refresh token:** You do **NOT** store this. It is an HTTP-only cookie (`sustina_refresh`) managed entirely by the cookie jar. See [Cookie Handling](#cookie-handling) below.
- **User info from login:** Save `user.id`, `user.role`, `user.organizationId`, and `user.organization` for routing and UI decisions.

---

## Cookie Handling

The refresh token is an HTTP-only cookie. Flutter's default `http` package does not handle cookies automatically. Use `dio` with `dio_cookie_manager` and `cookie_jar`.

**Setup:**

```dart
import 'package:dio/dio.dart';
import 'package:dio_cookie_manager/dio_cookie_manager.dart';
import 'package:cookie_jar/cookie_jar.dart';

final cookieJar = CookieJar();
final dio = Dio(BaseOptions(
  baseUrl: 'http://your-server:3000/api',
  contentType: 'application/json',
))
  ..interceptors.add(CookieManager(cookieJar));
```

**Key points:**

- After `POST /api/auth/login`, the `sustina_refresh` cookie is automatically saved by `CookieManager`.
- The cookie's `path` is `/api/auth`, so it is only sent to auth endpoints (`/api/auth/refresh`, `/api/auth/logout`).
- On `POST /api/auth/refresh`, the backend rotates the cookie (sends a new one). The cookie jar handles this automatically.
- On `POST /api/auth/logout`, the backend clears the cookie.
- Do **not** try to manually extract or forward the refresh token.

---

## Auto-Refresh Interceptor

Implement a Dio interceptor that automatically refreshes the token on 401 responses:

```dart
class AuthInterceptor extends Interceptor {
  final Dio dio;
  String? accessToken;
  bool _isRefreshing = false;

  AuthInterceptor(this.dio);

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    if (accessToken != null) {
      options.headers['Authorization'] = 'Bearer $accessToken';
    }
    handler.next(options);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    if (err.response?.statusCode == 401 && !_isRefreshing) {
      _isRefreshing = true;
      try {
        final response = await dio.post('/auth/refresh');
        accessToken = response.data['accessToken'];
        // Retry the original request
        final retryResponse = await dio.fetch(err.requestOptions
          ..headers['Authorization'] = 'Bearer $accessToken');
        handler.resolve(retryResponse);
      } catch (_) {
        // Refresh failed — redirect to login
        accessToken = null;
        handler.next(err);
      } finally {
        _isRefreshing = false;
      }
    } else {
      handler.next(err);
    }
  }
}
```

> This is a simplified example. In production, queue concurrent requests that arrive during refresh and replay them after the new token is obtained.

---

## Multipart/Form-Data File Uploads

Two endpoints accept file uploads:

| Endpoint | Field Name | Allowed Types | Max Size |
|----------|-----------|---------------|----------|
| `POST /api/registration/organizations` | `verificationDocument` | PDF only | 25 MB |
| `POST /api/data-entries/:id/documents` | `file` | PDF, XLSX, XLS, CSV, DOCX, JPEG, PNG | 25 MB |

**Registration upload example:**

```dart
final formData = FormData.fromMap({
  'legalName': 'Nile Industries',
  'hqCountry': 'Egypt',
  'firstReportingYear': 2026,
  'subIndustryId': 'uuid-here',
  'email': 'admin@company.com',
  'password': 'StrongPassword@123',
  'confirmPassword': 'StrongPassword@123',
  'termsAccepted': true,
  'verificationDocument': await MultipartFile.fromFile(
    filePath,
    filename: 'verification.pdf',
  ),
});

final response = await dio.post('/registration/organizations', data: formData);
```

**Evidence upload example:**

```dart
final formData = FormData.fromMap({
  'file': await MultipartFile.fromFile(filePath, filename: 'evidence.pdf'),
});

final response = await dio.post('/data-entries/$entryId/documents', data: formData);
```

> **Important:** File type is validated by magic bytes (binary content), not by file extension. Sending a non-PDF file renamed to `.pdf` will be rejected.

---

## JSON Parsing Considerations

### The `value` field in data entries is a Decimal string

Data entry values are stored as `Prisma.Decimal`. The API returns them as strings (e.g., `"1250.5"`), not numbers. When creating entries, also send `value` as a string.

```dart
// Reading
final valueStr = entry['value'] as String; // "1250.5"
final value = double.parse(valueStr);

// Sending
{'value': '1250.50'} // String, not number
```

### Nullable and optional fields

These fields can be `null` in API responses:

| Field | Context |
|-------|---------|
| `firstName` | User (ORG_ADMIN may not have first name set) |
| `lastName` | User |
| `organization` | User (null for SUPER_ADMIN) |
| `organizationId` | User (null for SUPER_ADMIN) |
| `departmentId` | User (ORG_ADMIN is not assigned to a department) |
| `department` | User/Employee |
| `notes` | Data entry |
| `description` | Permission, data item |
| `dataCollectorId` | Data entry |

Always use null-safe accessors when parsing these fields.

---

## Date and Time Format

All dates are ISO 8601 strings in UTC:

```
2026-11-05T18:40:52.882Z
```

Parse with `DateTime.parse()`:

```dart
final date = DateTime.parse(response['createdAt']);
```

---

## Pagination

The backend uses **inconsistent pagination wrappers** across modules:

| Module | Wrapper Key | Fields |
|--------|------------|--------|
| Admin registrations | `pagination` | `total`, `page`, `limit`, `totalPages` |
| Employees | `pagination` | `total`, `page`, `limit`, `totalPages` |
| Permissions | `meta` | `total`, `page`, `limit`, `totalPages` |
| Data entries | `meta` | `total` (no `page`/`limit`/`totalPages`) |
| Data management items | `pagination` | `page`, `limit`, `totalItems`, `totalPages`, `hasNextPage`, `hasPreviousPage` |

**Recommendation:** Create a flexible pagination parser that checks for both `pagination` and `meta` keys and handles missing fields gracefully.

```dart
// Example
final paginationData = response['pagination'] ?? response['meta'] ?? {};
final total = paginationData['total'] ?? paginationData['totalItems'] ?? 0;
final totalPages = paginationData['totalPages'] ?? 1;
```

---

## Period Key Formats

Data entries use a `periodKey` whose format depends on the KPI's `frequency`:

| Frequency | Format | Example |
|-----------|--------|---------|
| `MONTHLY` | `YYYY-MM` | `2026-01`, `2026-12` |
| `QUARTERLY` | `YYYY-Q[1-4]` | `2026-Q1`, `2026-Q4` |
| `ANNUAL` | `YYYY` | `2026` |

Always check the data item's `frequency` before constructing the `periodKey`.

---

## Important ID Relationships

| ID | Entity | Format | Where to Get It |
|----|--------|--------|-----------------|
| `sectorId` | Sector | UUID | `GET /api/sectors` → `[].id` |
| `industryId` | Industry | UUID | `GET /api/sectors/:sectorId/industries` → `[].id` |
| `subIndustryId` | Sub-Industry | UUID | `GET /api/industries/:industryId/sub-industries` → `[].id` |
| `organizationId` | Organization | UUID | Login response → `user.organizationId` |
| `departmentId` | Department | UUID | `GET /api/departments` → `departments[].id` |
| `userId` / `employeeId` | User | UUID | `GET /api/employees` → `employees[].id` or login → `user.id` |
| `permissionId` | Permission | UUID | `GET /api/permissions` → `data[].id` |
| `dataItemId` | ESG KPI Item | UUID | `GET /api/data-management/departments/:id/items` → `items[].id` |
| `dataEntryId` | Data Entry | UUID | `POST /api/data-entries` → `data.id` or `GET /api/data-entries` → `data[].id` |
| `documentId` | Document | UUID | Various document listing endpoints → `[].id` or `data[].id` |
| `referenceCode` | Registration | String (e.g., `SUS-REG-2026-257AAC63`) | `GET /api/admin/registrations` → `data[].referenceCode` |

> All IDs are UUIDs except `referenceCode`, which is a formatted string.

---

## Common Mistakes

1. **Sending the refresh token in the JSON body.** The refresh token is a cookie — never extract it or send it manually.

2. **Sending extra fields in the request body.** The backend has `forbidNonWhitelisted: true`. Any unknown property causes a 400 error. Only send fields that the DTO expects.

3. **Sending `value` as a number in data entries.** The `value` field must be a string (e.g., `"1250.50"`).

4. **Not including credentials in HTTP requests.** CORS is configured with `credentials: true`. The Dio client must send cookies with every auth-related request (handled by `CookieManager`).

5. **Assuming all pagination uses the same key.** Some endpoints use `pagination`, others use `meta`. See [Pagination](#pagination).

6. **Using wrong `periodKey` format.** Check the data item's `frequency` first. `YYYY-MM` for monthly, `YYYY-Q1` for quarterly, `YYYY` for annual.

7. **Trying to access another department's data as ORG_MEMBER.** ORG_MEMBER can only see their own department's data. This returns 403.

8. **Not handling the `message` field as both string and array.** Validation errors return `message` as an array. Other errors return a string.

9. **Assuming document URLs are permanent.** Document access URLs expire after **5 minutes**. Always request a fresh URL before viewing/downloading.

10. **Sending `permissionIds` as a partial list during employee update.** The `permissionIds` array in `PATCH /api/employees/:id` **replaces all** existing assignments. Always send the complete desired list.
