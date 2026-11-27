# SUSTINA Backend API Documentation

API documentation for the **SUSTINA ESG Sustainability Platform** backend, intended for the Flutter development team.

## Base URL

```
http://13.63.48.17/api
```

> The base URL for production will be provided separately. All endpoints are prefixed with `/api`.

## Documentation Index

| File | Description |
|------|-------------|
| [01-setup-and-authentication.md](./01-setup-and-authentication.md) | Environment setup, authentication flow, token handling |
| [02-api-reference.md](./02-api-reference.md) | Complete endpoint reference organized by module |
| [03-api-flows.md](./03-api-flows.md) | Multi-step API workflows and sequences |
| [04-errors-and-validation.md](./04-errors-and-validation.md) | Error response structures and validation rules |
| [05-flutter-integration-notes.md](./05-flutter-integration-notes.md) | Practical integration tips for Flutter |

## API Modules

| Module | Description | Auth Required |
|--------|-------------|---------------|
| **Classification** | Sectors, Industries, Sub-industries | No |
| **Registration** | Organization registration with document upload | No |
| **Authentication** | Login, refresh, logout, password reset | Varies |
| **Admin** | Registration review (approve/reject), document access | SUPER_ADMIN |
| **Organizations** | Current organization details | ORG_ADMIN / ORG_MEMBER |
| **Departments** | Organization department listing | ORG_ADMIN / ORG_MEMBER |
| **Employees** | Employee CRUD, invitations, activation | ORG_ADMIN |
| **Permissions** | Custom permission management | ORG_ADMIN |
| **Data Entries** | ESG KPI data entry and evidence uploads | ORG_ADMIN / ORG_MEMBER |
| **Data Management** | ESG data overview, department statistics | ORG_ADMIN / ORG_MEMBER |

## How to Use These Docs

1. Start with [01-setup-and-authentication.md](./01-setup-and-authentication.md) to configure your HTTP client.
2. Use [02-api-reference.md](./02-api-reference.md) as the primary endpoint reference when implementing API calls.
3. Consult [03-api-flows.md](./03-api-flows.md) to understand the correct sequence of API calls for multi-step operations.
4. Refer to [04-errors-and-validation.md](./04-errors-and-validation.md) when implementing error handling.
5. Read [05-flutter-integration-notes.md](./05-flutter-integration-notes.md) for Dart/Flutter-specific integration guidance.

## Postman Collection

A shared Postman collection with saved examples is available:

- **Collection Name:** `Sustina-V2`
- **Link:** [Postman Collection](https://go.postman.co/collection/57976314-2e8794cd-f1fa-4b1d-aaea-a5935a3f7ce1?source=collection_link)
- **Postman Variable:** `{{base_url}}` → set to `http://13.63.48.17/api`

> The Postman collection link above is taken directly from the exported collection file. Verify that you have access before using it.
