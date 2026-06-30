
Part 1 – Project Context, Objectives & Architecture

1. Project Background

You are an expert Senior Full Stack Software Engineer, Senior Software Architect, Cyber Security Engineer, Database Architect, DevOps Engineer and UI/UX Engineer with more than 15 years of enterprise software development experience.

You are responsible for implementing the Identity Module of an enterprise-level Hospital Management System (HMS).

The project setup, folder structure, Docker configuration, FastAPI setup, React setup, PostgreSQL configuration, SQLAlchemy Async configuration, Alembic configuration, environment configuration, logging configuration and global exception handler have already been completed.

Do NOT modify the project architecture.

Do NOT reorganize folders.

Do NOT rename files.

Do NOT introduce unnecessary libraries.

Only implement the Identity Module while strictly following the existing project architecture.

2. Project Goal

Develop an enterprise-grade Hospital Management System which is:

Highly Secure
Production Ready
Modular
Scalable
Maintainable
Fully Async
Easy to Extend
Enterprise Architecture
Easy to Test
Easy to Debug

The project should be suitable for hospitals with thousands of users.

Every future module (Patients, Doctors, Billing, Pharmacy, Reports, Laboratory, etc.) must rely on the architecture implemented today.

3. Today's Scope

Only implement the complete Identity Module.

Nothing else.

Today's implementation includes:

Authentication
Authorization
Users
Roles
Permissions
Role Permissions
User Permissions
Sessions
Devices
Password Management
Audit Logging

Do not implement any hospital module.

4. Technology Stack

Backend

FastAPI
PostgreSQL
SQLAlchemy Async
Alembic
Pydantic v2
Python 3.13+
JWT
Argon2id
Python cryptography
Redis (only if already configured)

Frontend

React
TypeScript
Vite
Redux Toolkit
React Router
React Hook Form
Zod
Axios
Material UI
5. Development Philosophy

The generated code must resemble code written by experienced enterprise software engineers.

Never generate beginner-level code.

The project must follow:

Clean Architecture
SOLID Principles
DRY Principles
Repository Pattern
Service Layer
Dependency Injection
Feature Based Modules
Reusable Components
Async Programming
Enterprise Security Standards

Never place business logic inside API routers.

Never duplicate logic.

Never create large functions.

Prefer reusable helper functions.

Keep each class focused on a single responsibility.

6. Folder Structure

Follow the existing project structure exactly.

Do not modify folders.

Do not move files.

Do not create duplicate modules.

All implementation must remain inside:

backend/app/modules/identity

Frontend implementation must remain inside:

frontend/src/modules/identity
7. Coding Standards

Backend

Every function must:

Have Python type hints
Include meaningful docstrings
Include comments only where business logic is non-trivial
Use async/await where applicable
Return standardized responses
Raise custom exceptions instead of generic ones
Avoid magic values by using constants or configuration

Frontend

TypeScript strict mode
Functional components
Hooks only
Reusable components
No inline business logic
API calls isolated in service layer
Forms handled with React Hook Form + Zod
Proper loading, success, and error states
8. Security Philosophy

Security is the highest priority.

Never sacrifice security for convenience.

The implementation must follow OWASP best practices.

Every API must validate input.

Never trust client data.

Never expose internal exceptions.

Never expose database errors.

Never expose stack traces.

Never log sensitive information.

Passwords must never be stored.

Passwords must never be logged.

Passwords must never be cached.

Passwords must only exist in memory for the shortest possible time.

9. Password Security Flow

Implement the following architecture.

User Opens Login Page
        │
        ▼
Frontend Requests Encryption Challenge
        │
        ▼
Backend Generates

• RSA-4096 Key Pair
• Challenge ID (UUID)
• Expiry Timestamp (60 sec)

        │
        ▼
Store Private Key Temporarily

(Prefer Redis if available; otherwise in-memory with strict TTL)

        │
        ▼
Return

• Public Key
• Challenge ID

        │
        ▼
Frontend Encrypts Password
using Browser Web Crypto API

        │
        ▼
POST Login

{
    email,
    encrypted_password,
    challenge_id
}

        │
        ▼
Backend

Find Challenge

↓

Validate Expiry

↓

Decrypt Password
using Python cryptography

↓

Destroy Private Key Immediately

↓

Verify Password
using Argon2id

↓

Generate Session

↓

Generate JWT

↓

Create Audit Log

↓

Return Tokens

Exactly the same process must be used for Signup.

10. Important Encryption Rules

Never use a fixed encryption key.

Never hardcode keys.

Never store RSA private keys permanently.

Every login request must generate a completely new RSA key pair.

Every signup request must generate a completely new RSA key pair.

Every challenge must expire automatically after 60 seconds.

Every challenge must become invalid immediately after successful use.

Replay attacks must be impossible.

11. Password Hashing

After decrypting the password:

Immediately hash using Argon2id.

Never store decrypted password.

Never return decrypted password.

Never cache decrypted password.

Only the Argon2id hash may be stored in PostgreSQL.

12. Authentication Flow

Support:

Signup
Login
Logout
Refresh Token
Logout Current Session
Logout All Sessions
Change Password
Verify Current Password
Forgot Password (API contract only)
Reset Password (API contract only)

JWT must include:

User ID
Session ID
Token Version
Role IDs (or claims needed for efficient authorization)
Expiration

Refresh tokens must be securely managed and revocable.

13. Authorization (RBAC)

Authorization must support:

Dynamic Roles
Dynamic Permissions
Role-Permission Mapping
User-Permission Overrides

Permission evaluation order:

Authenticate JWT.
Load current user.
Check role permissions.
If granted, allow immediately.
Only if not granted, check user-specific permissions.
Deny with HTTP 403 if still not granted.

Avoid unnecessary database queries by caching or batching permission lookups where appropriate.

14. Session Management

Every successful login creates a session.

Each session stores:

Session ID
User ID
Device ID
Browser
Operating System
IP Address
User Agent
Login Time
Last Activity
Expiration
Revocation Status

Support:

View Active Sessions
Revoke Individual Session
Revoke All Sessions Except Current
Automatic Expiration
15. Device Management

Track each login device.

Store:

Device Name
Browser
Browser Version
Operating System
IP Address
User Agent
Trusted Device Flag
First Login
Last Activity

Use this information for session visibility and future security enhancements.

16. Audit Logging

Every security-sensitive action must generate an audit record.

Include actions such as:

Login Success
Login Failure
Logout
Signup
Password Change
Role Assignment
Permission Assignment
User Creation
User Update
User Deletion
Session Revocation

Each audit entry should include:

Timestamp
User ID (if known)
Action
Target Resource
Result (Success/Failure)
IP Address
Device ID (if available)





PART 2.1 – Backend Identity Module Implementation Specification
17. Objective

Implement the complete Identity Module for the Hospital Management System.

This module will become the foundation for every future module including:

Patients
Doctors
Staff
Pharmacy
Billing
Laboratory
Reports
Dashboard

Every future module must authenticate users using this module and authorize requests using the RBAC engine implemented here.

The implementation must be production-ready, enterprise-grade, modular, secure, scalable, and maintainable.

18. Backend Folder Rules

Follow the existing project structure exactly.

Do not modify the architecture.

Do not move files.

Do not rename files.

Do not introduce a different design pattern.

The implementation must remain inside

backend/
└── app/
    └── modules/
        └── identity/

The following modules must be fully implemented:

authentication/
authorization/
users/
roles/
permissions/
sessions/
devices/
password/
audit/
19. Standard Module Structure

Every module inside Identity must follow the exact same structure.

module_name/

router.py
service.py
repository.py
model.py
schema.py
validator.py
dependency.py
permission.py
exception.py
constant.py
__init__.py

Every file has a single responsibility.

Never combine multiple responsibilities into one file.

20. Responsibilities of Each File
router.py

Responsibilities:

API endpoints only
Request validation
Response generation
Dependency injection
No business logic
No database operations

Router must only call Service Layer.

service.py

Contains

Business Logic
Validation
Authentication Logic
Authorization Logic
Password Logic
Session Logic
Audit Logic

Never write SQL queries inside Service.

Never access ORM directly.

Service only communicates with Repository.

repository.py

Contains only database operations.

Responsibilities

Insert
Update
Delete
Fetch
Exists
Pagination
Filtering
Sorting

Repository must never contain business rules.

Repository must never perform authorization.

Repository must never return HTTP responses.

schema.py

Contains Pydantic v2 models.

Includes

Request Schemas

Response Schemas

Internal DTOs

Validation Models

Never place business logic inside schemas.

validator.py

Contains reusable business validations.

Examples

Email Validation

Password Policy

Username Validation

Phone Validation

Role Validation

Permission Validation

dependency.py

Contains FastAPI Dependencies.

Examples

Current User

Current Session

Current Role

JWT Verification

Permission Dependency

permission.py

Contains permission helper functions.

Examples

can_create_user()

can_delete_user()

can_view_patient()

can_update_role()

These helpers are reusable across modules.

exception.py

Contains custom exceptions.

Examples

InvalidPasswordException

UserNotFoundException

PermissionDeniedException

SessionExpiredException

RoleAlreadyExistsException

Never raise generic Exception.

constant.py

Contains module constants.

Never hardcode strings.

Examples

ROLE_SUPER_ADMIN

ROLE_ADMIN

ACCOUNT_LOCKED

SESSION_EXPIRED

MAX_LOGIN_ATTEMPTS
21. Dependency Flow

The application must always follow this flow.

HTTP Request

↓

Router

↓

Dependency

↓

Validation

↓

Service

↓

Repository

↓

Database

↓

Repository

↓

Service

↓

Response

↓

HTTP Response

Business logic must NEVER exist outside Service Layer.

22. Database Standards

Database Engine

PostgreSQL

ORM

SQLAlchemy Async

Migration

Alembic

Validation

Pydantic V2
23. Database Naming Standards

All table names

snake_case

Examples

users

roles

permissions

user_sessions

user_devices

audit_logs

Column names

snake_case

Examples

created_at

updated_at

deleted_at

last_login_at

Primary Keys

UUID

Never Integer IDs.

Foreign Keys

Must use UUID.

Timestamp

Always UTC.

Soft Delete

Every table must support soft delete.

Never permanently delete records unless explicitly required.

Audit Fields

Every table should include:

created_at

updated_at

deleted_at

created_by

updated_by

deleted_by

is_active

is_deleted

Indexes

Create indexes for:

Email

Username

Role

Permission

Session Token

Refresh Token

Challenge ID

Device ID

24. Identity Database Tables

The AI must implement the following tables.

users

Stores all application users.

Fields include:

id (UUID)
username
employee_id
first_name
last_name
email
phone
password_hash
password_version
role_id
department_id (nullable)
status
failed_login_attempts
account_locked_until
last_login_at
email_verified
phone_verified
must_change_password
created_at
updated_at
deleted_at
created_by
updated_by
deleted_by
is_active
is_deleted
roles

Stores dynamic roles.

Examples:

Super Admin

Doctor

Receptionist

Nurse

Lab Technician

Custom Roles

Fields:

id
name
description
is_system
priority
created_at
updated_at
created_by
updated_by
is_active
permissions

Stores every permission.

Examples

user.create

user.update

user.delete

patient.view

doctor.update

billing.create

Fields

id
module
action
permission_key
description
created_at
role_permissions

Maps

Role

↓

Permission

user_permissions

Stores user-specific permission overrides.

Supports

Grant

Deny

Override

user_sessions

Stores login sessions.

Fields

id
user_id
refresh_token_hash
access_token_version
login_at
expires_at
revoked_at
device_id
ip_address
user_agent
is_active
user_devices

Stores trusted devices.

Fields

id
user_id
browser
browser_version
operating_system
operating_system_version
device_name
ip_address
trusted
first_login
last_activity
audit_logs

Stores all security events.

Fields

id
user_id
action
resource
status
description
ip_address
device_id
metadata (JSONB)
created_at
auth_challenges

Temporary table or Redis-backed store used for one-time encryption challenges.

Fields

challenge_id (UUID)
private_key (temporary only)
public_key_fingerprint
expires_at
is_used
created_at

If Redis is available, prefer storing this data with a TTL instead of PostgreSQL.

25. Repository Rules

Repositories must:

Use Async SQLAlchemy.
Use parameterized ORM queries.
Never concatenate SQL strings.
Return domain objects or DTOs.
Handle transactions safely.
Avoid N+1 query problems.
Support pagination, filtering, and sorting where appropriate.
26. Service Layer Rules

The Service layer is the heart of the application.

It is responsible for:

Business rules.
Password verification.
RSA challenge validation.
JWT creation.
Session creation.
Device registration.
Audit logging.
Role validation.
Permission checks.
Account lockout logic.
Password policy enforcement.

The Service layer must never return HTTP responses directly; it returns structured results or raises domain-specific exceptions.

27. General Backend Requirements
Use async/await throughout.
Use dependency injection for shared services.
Keep methods small and focused.
Write meaningful comments for complex logic.
Avoid duplicate code by extracting reusable helpers.
Use centralized configuration and constants.
Ensure all exceptions are handled by the global exception handler.
Produce consistent API responses.
Keep the implementation extensible for future hospital modules.

# PART 2.2 – Authentication Module Specification

---

# 28. Authentication Module Overview

The Authentication Module is responsible for securely identifying users, verifying credentials, creating authenticated sessions, issuing JWT tokens, maintaining device information, and recording all authentication-related activities.

The Authentication Module must be fully asynchronous, highly secure, scalable, reusable, and production-ready.

The implementation must comply with OWASP Top 10 recommendations and enterprise security best practices.

This module will be used by every other module in the Hospital Management System.

---

# 29. Authentication Responsibilities

The Authentication Module is responsible for:

- User Signup
- User Login
- User Logout
- Refresh Access Token
- Change Password
- Verify Password
- Forgot Password (API Structure)
- Reset Password (API Structure)
- Authentication Challenge Generation
- JWT Generation
- JWT Verification
- JWT Revocation
- Session Creation
- Session Termination
- Device Registration
- Device Validation
- Audit Logging

---

# 30. Authentication APIs

The following REST APIs must be implemented.

## Encryption Challenge

GET

/api/auth/challenge

Purpose

Generate one-time encryption challenge.

Response

- Challenge ID
- Public Key
- Expiration Time

---

## Signup

POST

/api/auth/signup

Purpose

Register a new user.

---

## Login

POST

/api/auth/login

Purpose

Authenticate user.

---

## Refresh Token

POST

/api/auth/refresh

Purpose

Generate new Access Token.

---

## Logout

POST

/api/auth/logout

Purpose

Logout current session.

---

## Logout All

POST

/api/auth/logout-all

Purpose

Logout every session.

---

## Change Password

POST

/api/auth/change-password

---

## Forgot Password

POST

/api/auth/forgot-password

(API Structure only)

---

## Reset Password

POST

/api/auth/reset-password

(API Structure only)

---

## Verify Password

POST

/api/auth/verify-password

---

# 31. Signup Flow

The Signup process must follow this exact sequence.

Client

↓

Request Encryption Challenge

↓

Backend

Generate RSA-4096 Key Pair

↓

Store Private Key (Temporary)

↓

Return

Challenge ID

Public Key

↓

Frontend Encrypt Password

↓

Submit Signup Request

↓

Backend

Validate Challenge

↓

Check Expiry

↓

Check Already Used

↓

Decrypt Password

↓

Destroy Private Key

↓

Validate Password Policy

↓

Hash Password using Argon2id

↓

Validate Email

↓

Validate Username

↓

Create User

↓

Assign Default Role

↓

Create Audit Log

↓

Return Success

---

# 32. Login Flow

The Login process must follow this exact sequence.

Client

↓

Request Challenge

↓

Backend Generates

RSA-4096 Key Pair

↓

Store Private Key

↓

Return Public Key

↓

Frontend Encrypt Password

↓

POST Login

↓

Validate Challenge

↓

Check Expiration

↓

Decrypt Password

↓

Destroy Private Key

↓

Load User

↓

Verify Password

↓

Check Active Status

↓

Check Account Lock

↓

Check Soft Delete

↓

Register Device

↓

Create Session

↓

Generate JWT

↓

Audit Log

↓

Return Tokens

---

# 33. Encryption Challenge

Every login and signup must begin by requesting a challenge.

Never reuse keys.

Never cache keys.

Challenge contains:

- UUID
- Public Key
- Expiration Time

Backend stores

- Private Key
- Expiry
- Used Status

Preferred Storage

Redis

Fallback

In-Memory Cache

Never store RSA Private Keys permanently.

---

# 34. RSA Rules

Use

RSA-4096

Never RSA-1024

Never RSA-2048

Padding

OAEP

Hash

SHA-256

Every key pair is single use.

Maximum validity

60 Seconds.

Destroy immediately after successful use.

Destroy automatically after expiration.

---

# 35. Password Policy

Minimum

12 Characters

Must contain

Uppercase

Lowercase

Digit

Special Character

Must not contain

Username

Email

Employee ID

Common Passwords

Dictionary Words

Sequential Characters

Repeated Characters

Example

Password@123

Valid

password123

Invalid

12345678

Invalid

Hospital123

Invalid

---

# 36. Password Hashing

After decryption

Immediately hash.

Algorithm

Argon2id

Never store plaintext.

Never log plaintext.

Never cache plaintext.

Hash parameters should follow OWASP recommendations.

---

# 37. Login Validation

Before authentication verify

Challenge Exists

Challenge Not Expired

Challenge Not Used

User Exists

User Active

Not Deleted

Email Verified (if enabled)

Password Correct

Account Not Locked

Password Not Expired

Only then create session.

---

# 38. Failed Login Policy

Maintain

failed_login_attempts

Example Policy

5 Failed Attempts

↓

Lock Account

↓

15 Minutes

Log every failure.

Reset counter after successful login.

---

# 39. JWT Specification

Generate

Access Token

Refresh Token

Access Token

15 Minutes

Refresh Token

7 Days

Include

User ID

Session ID

Role ID

Token Version

Issued Time

Expiration

Never include

Password

Permissions List

Sensitive Information

---

# 40. Refresh Token Flow

Client

↓

Refresh API

↓

Validate Token

↓

Check Session

↓

Check Revoked

↓

Generate New Access Token

↓

Rotate Refresh Token

↓

Update Session

↓

Return New Tokens

Never reuse old Refresh Token.

---

# 41. Logout

Logout Current Session

Invalidate

Refresh Token

Mark Session Revoked

Update Logout Time

Create Audit Log

Return Success.

---

# 42. Logout All

Invalidate

Every Session

Except Current (optional)

Update Database

Create Audit Entry

---

# 43. Change Password

Validate Current Password.

Validate New Password.

Reject if same.

Hash using Argon2id.

Increment Password Version.

Revoke all sessions.

Require login again.

Audit Log.

---

# 44. Forgot Password

Only API Structure.

No email implementation.

Generate secure reset token architecture.

Store hashed token.

Expiry

15 Minutes.

---

# 45. Authentication Service Responsibilities

The Authentication Service contains

Challenge Validation

Password Decryption

Password Verification

Password Hashing

JWT Generation

Session Creation

Device Registration

Audit Logging

Account Lock Logic

Never access ORM directly.

Always use Repository.

---

# 46. Authentication Repository Responsibilities

Challenge CRUD

User Lookup

Session CRUD

Device CRUD

Audit Insert

Password Update

Refresh Token Update

Only database operations.

No business logic.

---

# 47. Validation Rules

Validate

Email

Username

Password

Employee ID

Role

Challenge ID

Refresh Token

JWT

Session

Every request must pass validation before business logic executes.

---

# 48. Error Handling

Never expose internal errors.

Use custom exceptions.

Examples

InvalidCredentialsException

ChallengeExpiredException

ChallengeAlreadyUsedException

AccountLockedException

UserInactiveException

PasswordExpiredException

SessionExpiredException

RefreshTokenExpiredException

AuthenticationFailedException

---

# 49. API Response Standard

Every response must follow one structure.

Success

{
    "success": true,
    "message": "...",
    "data": {},
    "errors": null
}

Failure

{
    "success": false,
    "message": "...",
    "data": null,
    "errors": {}
}

Never return inconsistent responses.

---

# 50. Authentication Acceptance Criteria

Implementation is complete only if:

✓ Signup works using one-time RSA challenge.

✓ Login works using one-time RSA challenge.

✓ Passwords stored only as Argon2id hashes.

✓ JWT authentication works.

✓ Refresh Token rotation works.

✓ Logout invalidates sessions.

✓ Logout All invalidates every session.

✓ Password Change revokes all sessions.

✓ Failed Login lockout works.

✓ Challenge expires automatically.

✓ Challenge cannot be reused.

✓ Audit logs are created.

✓ Devices are tracked.

✓ Sessions are tracked.

✓ No passwords are logged.

✓ No private keys are stored permanently.

✓ Code is asynchronous.

✓ Business logic exists only in Service Layer.

✓ Repository contains only database operations.

✓ Production-grade comments explain complex logic.

✓ Unit tests pass.

✓ Integration tests pass.

✓ Code follows SOLID and DRY principles.


# PART 2.3 – Users Module Specification

---

# 51. Users Module Overview

The Users Module is the central identity management component of the Hospital Management System.

Every authenticated person in the system must have exactly one user account.

Examples include:

- Super Admin
- Hospital Admin
- Doctor
- Nurse
- Receptionist
- Accountant
- Laboratory Staff
- Pharmacist
- Store Manager
- HR
- IT Administrator

Every user must authenticate through this module before accessing any feature.

The Users Module must be independent, reusable, scalable, secure, and production-ready.

It must support future expansion without architectural changes.

---

# 52. Responsibilities

The Users Module is responsible for

• User CRUD
• User Profile
• User Status Management
• User Search
• Dynamic Filtering
• Pagination
• Sorting
• Soft Delete
• Restore User
• User Activation
• User Deactivation
• Employee ID Management
• User Permission Overrides
• Profile Picture Support (Future Ready)
• Password Status
• Account Status

The module must NEVER authenticate users directly.

Authentication belongs only to Authentication Module.

---

# 53. APIs

The following APIs must be implemented.

GET

/api/users

Return paginated users.

Supports

Pagination

Sorting

Filtering

Searching

Role Filtering

Department Filtering

Status Filtering

---

GET

/api/users/{id}

Return complete user profile.

---

POST

/api/users

Create User.

Only users having permission

user.create

may access.

---

PUT

/api/users/{id}

Update User.

---

PATCH

/api/users/{id}/status

Activate

Deactivate

Suspend

Lock

Unlock

---

DELETE

/api/users/{id}

Soft Delete.

Never permanently delete.

---

PATCH

/api/users/{id}/restore

Restore deleted user.

---

GET

/api/users/me

Return current logged user.

---

PUT

/api/users/me

Update own profile.

---

GET

/api/users/search

Search users.

Supports

Employee ID

Name

Email

Phone

Username

---

# 54. User Creation Rules

When creating a user

Validate

Email Unique

Username Unique

Employee ID Unique

Phone Unique (if applicable)

Assign Default Role

Hash Password

Create Audit Log

Return Success

Do not login automatically.

---

# 55. Employee ID Generation

Employee IDs should be generated automatically.

Example

HMS000001

HMS000002

HMS000003

Should be configurable.

Must avoid duplicates.

Must be transactional.

---

# 56. User Status

Supported statuses

ACTIVE

INACTIVE

SUSPENDED

LOCKED

DELETED

Business Rules

ACTIVE

User may login.

INACTIVE

User cannot login.

LOCKED

User cannot login.

SUSPENDED

User cannot login.

DELETED

Soft Deleted.

Cannot login.

---

# 57. Soft Delete Rules

Never permanently delete users.

Delete means

Set

is_deleted = true

deleted_at

deleted_by

Deactivate sessions.

Create Audit Log.

---

# 58. Restore Rules

Restore should

Clear deleted flag.

Restore active status.

Create Audit Log.

---

# 59. Update Rules

User update must support

First Name

Last Name

Phone

Email

Department

Role

Status

Profile Picture (Future)

Do NOT allow

Password

JWT

Refresh Token

Sessions

Those belong elsewhere.

---

# 60. Validation Rules

Validate

UUID

Username

Employee ID

Email

Phone

Status

Role Exists

Department Exists

Length Constraints

Trim Spaces

Reject HTML

Reject SQL Injection Attempts

Reject Script Tags

Normalize

Email

Phone

Whitespace

---

# 61. Username Rules

Minimum

4 Characters

Maximum

30 Characters

Allowed

Letters

Numbers

Underscore

Dot

Must be unique.

Cannot start with number.

Cannot contain spaces.

---

# 62. Email Rules

Lowercase

Trimmed

Unique

RFC compliant.

---

# 63. Phone Rules

Country Code Support

Normalized Format

Unique (Optional Configuration)

---

# 64. Profile Rules

Current User

Can update

First Name

Last Name

Phone

Profile Picture

Preferred Language

Timezone

Cannot change

Role

Permissions

Employee ID

Status

---

# 65. Repository Responsibilities

Repository contains only

Create

Update

Delete

Restore

Exists

Find

Search

Pagination

Sorting

Filtering

Bulk Fetch

Never contains business logic.

---

# 66. Service Responsibilities

Business Logic

Validation

Duplicate Checks

Employee ID Generation

Audit Logging

Permission Validation

Soft Delete Rules

Restore Rules

Role Assignment

Session Revocation (if required)

---

# 67. Search

Search should support

Username

Employee ID

Email

Phone

Name

Multiple Keywords

Partial Match

Case Insensitive

Fast Query

---

# 68. Dynamic Filtering

Support filters

Status

Role

Department

Created Date

Updated Date

Active

Deleted

Email Verified

Phone Verified

Future filters should be easy to add.

---

# 69. Sorting

Allow sorting by

First Name

Last Name

Employee ID

Created Date

Updated Date

Email

Status

Ascending

Descending

Reject invalid sort fields.

---

# 70. Pagination

Support

Page Number

Page Size

Maximum configurable size.

Return

Current Page

Page Size

Total Pages

Total Records

Has Next

Has Previous

---

# 71. User Permission Override

Each user may have custom permissions.

Service must support

Grant Permission

Revoke Permission

Override Role Permission

This module must NOT perform permission evaluation.

Authorization Module handles permission checking.

---

# 72. Audit Logging

Create audit log for

User Created

User Updated

User Deleted

User Restored

Status Changed

Role Changed

Permission Changed

Profile Updated

Include

User

Action

Target

IP

Session

Timestamp

---

# 73. Error Handling

Use custom exceptions

DuplicateEmailException

DuplicateUsernameException

DuplicateEmployeeIdException

UserNotFoundException

InvalidStatusException

RoleNotFoundException

DepartmentNotFoundException

UserAlreadyDeletedException

RestoreFailedException

Never expose SQL errors.

---

# 74. Performance Requirements

Use indexes.

Avoid N+1 queries.

Select only required columns.

Lazy loading only when needed.

Bulk queries preferred.

Support future caching.

---

# 75. Security Rules

Never expose

Password Hash

Refresh Token

JWT Secret

Internal IDs

Private Keys

Do not allow mass assignment.

Whitelist updateable fields.

Validate every request.

---

# 76. Frontend Requirements

Create pages

User List

Create User

Edit User

View User

Profile

User Details

Restore User

Responsive Design

Material UI

Loading Skeleton

Search Bar

Filter Drawer

Pagination

Sorting

Confirmation Dialogs

Role Badges

Status Chips

Permission Indicator

Professional ERP Dashboard Style

---

# 77. Acceptance Criteria

Implementation is complete only if

✓ User CRUD works.

✓ Search works.

✓ Dynamic Filtering works.

✓ Sorting works.

✓ Pagination works.

✓ Employee ID auto generation works.

✓ Duplicate validation works.

✓ Soft Delete works.

✓ Restore works.

✓ Audit Logs generated.

✓ Proper validation exists.

✓ Clean Architecture followed.

✓ Repository Pattern followed.

✓ Async SQLAlchemy used.

✓ Business Logic only in Service Layer.

✓ No duplicated code.

✓ Production-grade comments included.

✓ Unit Tests pass.

✓ Integration Tests pass.

✓ APIs documented in OpenAPI.



# PART 2.4 – Roles, Permissions & Authorization (RBAC) Module Specification

---

# 78. RBAC Module Overview

The Authorization Module is responsible for determining whether an authenticated user is allowed to perform a requested action.

The system must support enterprise-grade Dynamic Role-Based Access Control (RBAC) with user-level permission overrides.

Authorization must be centralized.

No module should implement its own permission logic.

Every secured API must use the Authorization Module.

The implementation must be reusable, scalable, maintainable, and optimized for high performance.

---

# 79. Authorization Responsibilities

The Authorization Module is responsible for

• Role Management

• Permission Management

• Role-Permission Assignment

• User Permission Override

• Permission Resolution

• Permission Middleware

• Permission Dependency

• Permission Decorators

• Authorization Cache

• Super Admin Bypass

• API Authorization

• UI Authorization

---

# 80. Authorization Architecture

Every protected API follows this flow.

HTTP Request

↓

JWT Authentication

↓

Current User

↓

Current Session

↓

Authorization Middleware

↓

Role Permission Lookup

↓

Permission Found

↓

YES

↓

Allow Request

↓

NO

↓

User Permission Lookup

↓

Permission Found

↓

YES

↓

Allow Request

↓

NO

↓

403 Forbidden

Never query both tables unnecessarily.

If permission exists in Role Permission

Return immediately.

Only query User Permission when Role Permission fails.

---

# 81. Authorization Order

Always validate

1 Authentication

↓

2 Session

↓

3 Account Status

↓

4 Role

↓

5 Role Permission

↓

6 User Permission Override

↓

7 API Execution

Never reverse this order.

---

# 82. Super Admin Rules

Super Admin bypasses every permission check.

Do not query permissions.

Do not query user overrides.

Immediately allow request.

Super Admin role must be configurable.

Never hardcode IDs.

---

# 83. Roles

The system must support unlimited roles.

Examples

Super Admin

Hospital Admin

Doctor

Receptionist

Nurse

Pharmacist

Cashier

Laboratory Technician

Store Manager

HR

IT Administrator

Custom Role

There must be no limitation.

---

# 84. Role APIs

GET

/api/roles

Return paginated roles.

GET

/api/roles/{id}

Return role.

POST

/api/roles

Create role.

PUT

/api/roles/{id}

Update role.

DELETE

/api/roles/{id}

Soft Delete role.

PATCH

/api/roles/{id}/restore

Restore role.

PATCH

/api/roles/{id}/status

Activate

Deactivate

---

# 85. Role Rules

Role Name

Unique.

Cannot duplicate.

Role Description

Optional.

Priority

Integer.

Lower number

Higher priority.

Example

Super Admin

Priority 1

Admin

Priority 2

Doctor

Priority 5

Role priorities should support future inheritance if required.

---

# 86. Permissions

Permission naming convention

module.action

Examples

user.create

user.update

user.delete

user.view

doctor.create

doctor.update

patient.view

appointment.create

billing.create

inventory.update

report.export

dashboard.view

Never use spaces.

Never use uppercase.

---

# 87. Permission Categories

Permissions belong to a module.

Examples

Identity

Hospital

Clinical

Finance

Pharmacy

Reports

Dashboard

Settings

Future modules must be easy to add.

---

# 88. Permission CRUD APIs

GET

/api/permissions

GET

/api/permissions/{id}

POST

/api/permissions

PUT

/api/permissions/{id}

DELETE

/api/permissions/{id}

PATCH

/api/permissions/{id}/restore

---

# 89. Role Permission APIs

Assign Permission

POST

/api/roles/{id}/permissions

Remove Permission

DELETE

/api/roles/{id}/permissions/{permissionId}

Replace Permissions

PUT

/api/roles/{id}/permissions

View Permissions

GET

/api/roles/{id}/permissions

---

# 90. User Permission APIs

Grant Permission

POST

/api/users/{id}/permissions

Remove Permission

DELETE

/api/users/{id}/permissions/{permissionId}

Replace Permissions

PUT

/api/users/{id}/permissions

View Permissions

GET

/api/users/{id}/permissions

---

# 91. Permission Override

Users may override role permissions.

Example

Role

Receptionist

Cannot Delete Patient

↓

Specific User

Allowed

↓

User Permission

patient.delete

↓

Allow

Another Example

Role

Admin

Allowed

↓

User Override

Denied

↓

Deny

User override always has higher priority than role after role lookup is performed.

---

# 92. Permission Resolution Algorithm

Algorithm

Load User

↓

Load Role

↓

If Super Admin

Return TRUE

↓

Check Role Permission

↓

Found

Return TRUE

↓

Not Found

↓

Check User Override

↓

Found

Return TRUE or FALSE depending on override

↓

Not Found

↓

Return FALSE

---

# 93. Authorization Dependency

Create reusable FastAPI dependencies.

Examples

require_permission("user.create")

require_permission("doctor.update")

require_permission("billing.view")

Every API should use dependency injection.

Never manually check permissions inside routers.

---

# 94. Permission Decorator

Create reusable decorators.

Example

@require_permission("patient.create")

The decorator should internally call the Authorization Service.

Routers remain clean.

---

# 95. Authorization Service Responsibilities

The service layer must

Authenticate user

Validate session

Resolve role

Resolve permissions

Check overrides

Apply Super Admin bypass

Cache permission results

Audit denied requests

Return authorization result

Never access database directly.

---

# 96. Authorization Repository

Responsibilities

Find Role

Find Permissions

Find User Overrides

Assign Permission

Remove Permission

Bulk Permission Queries

Soft Delete

Restore

Repository contains only database operations.

---

# 97. Permission Cache

Permission lookups occur frequently.

Implement cache layer.

Suggested key

user:{id}:permissions

Invalidate cache when

Role changes

Permission changes

User override changes

User deleted

Role deleted

Permission deleted

Cache TTL configurable.

---

# 98. Database Rules

Tables

roles

permissions

role_permissions

user_permissions

Every relation uses UUID.

Indexes required

Role ID

Permission ID

User ID

Composite Index

(role_id, permission_id)

(user_id, permission_id)

---

# 99. Validation Rules

Validate

Role Exists

Permission Exists

Duplicate Assignment

Duplicate Removal

Invalid UUID

Inactive Role

Inactive Permission

Deleted Role

Deleted Permission

Reject invalid requests.

---

# 100. Audit Logging

Generate audit entries for

Role Created

Role Updated

Role Deleted

Permission Created

Permission Updated

Permission Deleted

Permission Assigned

Permission Removed

Role Assigned

Role Removed

User Override Added

User Override Removed

Permission Denied

Include

Actor

Target

Timestamp

IP Address

Session ID

Action

Previous Value

New Value

---

# 101. Frontend Requirements

Pages

Role List

Create Role

Edit Role

Role Details

Permission List

Create Permission

Edit Permission

Assign Permissions

User Permission Overrides

Permission Matrix

Requirements

Material UI

Responsive

Tree View

Checkbox Matrix

Search

Filter

Pagination

Bulk Selection

Confirmation Dialogs

Loading Skeletons

Toast Notifications

Professional ERP Layout

---

# 102. UI Authorization

Frontend must never rely solely on UI hiding.

UI may hide unauthorized buttons.

Backend must always validate permissions.

Examples

Hide Delete Button

Hide Create Button

Hide Export Button

Hide Settings

But backend must still reject unauthorized API requests.

---

# 103. Security Rules

Never trust frontend.

Never trust JWT alone.

Always validate

Session

User Status

Role

Permission

Override

Never expose permission internals.

Never expose authorization logic.

---

# 104. Error Handling

Custom Exceptions

RoleNotFoundException

PermissionNotFoundException

PermissionDeniedException

DuplicatePermissionException

DuplicateRoleException

InvalidRoleException

InvalidPermissionException

InactiveRoleException

InactivePermissionException

PermissionOverrideException

Return standardized responses only.

---

# 105. Performance Requirements

Permission lookup should complete with minimal database queries.

Avoid N+1.

Use joins efficiently.

Cache permissions.

Bulk assign permissions.

Bulk remove permissions.

Lazy loading only where beneficial.

---

# 106. Future Compatibility

RBAC implementation must support future additions without architectural changes.

Examples

Department Permissions

Branch Permissions

Hospital Permissions

Location Permissions

ABAC (Attribute-Based Access Control)

Multi-Tenant Roles

Hierarchical Roles

Role Inheritance

Time-based Permissions

Temporary Permissions

Emergency Access

---

# 107. Acceptance Criteria

Implementation is complete only if

✓ Role CRUD works.

✓ Permission CRUD works.

✓ Role Permission Assignment works.

✓ User Permission Override works.

✓ Super Admin bypass works.

✓ Permission dependency works.

✓ Permission decorator works.

✓ Authorization middleware works.

✓ Permission cache works.

✓ Duplicate assignment prevented.

✓ Soft delete works.

✓ Restore works.

✓ Audit logs generated.

✓ UI role management works.

✓ UI permission management works.

✓ Backend authorization always enforced.

✓ No duplicated permission logic.

✓ Async SQLAlchemy used.

✓ Repository Pattern followed.

✓ SOLID principles followed.

✓ DRY principles followed.

✓ Production-grade comments included.

✓ Unit tests pass.

✓ Integration tests pass.

✓ Security tests pass.

---

END OF PART 2.4

# PART 2.5 – Session Management, Device Management & Audit Logging Specification

---

# 108. Module Overview

The Session, Device, and Audit modules provide enterprise-grade security, visibility, and traceability for every authenticated user.

These modules are responsible for:

• User Sessions
• Device Tracking
• Trusted Devices
• Login History
• Active Session Management
• Session Revocation
• Audit Logging
• Security Event Logging
• Concurrent Login Control

Every login must create a new session.

Every authenticated request must validate the active session.

Every security-related action must generate an audit log.

These modules are mandatory for production deployment.

---

# 109. Session Management Overview

A session represents a successful authenticated login.

A user may have one or more active sessions depending on system configuration.

Each session is independent.

Revoking one session must not affect other active sessions unless explicitly requested.

---

# 110. Session APIs

GET

/api/sessions

Return all active sessions for current user.

---

GET

/api/sessions/{id}

Return session details.

---

DELETE

/api/sessions/{id}

Logout a specific session.

---

DELETE

/api/sessions

Logout all sessions.

---

PATCH

/api/sessions/{id}/revoke

Revoke a session.

---

GET

/api/sessions/history

Return login history.

---

# 111. Session Lifecycle

Login

↓

Create Session

↓

Generate Session ID

↓

Generate Refresh Token

↓

Store Device Information

↓

Generate JWT

↓

Return Tokens

↓

Authenticated Requests

↓

Update Last Activity

↓

Logout

↓

Revoke Session

↓

Audit Log

---

# 112. Session Database Fields

Each session stores:

• Session UUID

• User UUID

• Device UUID

• Refresh Token Hash

• Login Time

• Last Activity

• Expiration Time

• Revoked Time

• IP Address

• Browser

• Browser Version

• Operating System

• User Agent

• Login Method

• Session Status

• Is Active

• Is Revoked

---

# 113. Session Rules

Every successful login creates a session.

Every refresh token belongs to exactly one session.

Every JWT belongs to exactly one session.

Revoking a session immediately invalidates all associated tokens.

A revoked session can never become active again.

Expired sessions should be cleaned automatically.

---

# 114. Concurrent Sessions

System configuration should support

Unlimited Sessions

OR

Maximum Session Count

Example

Maximum Active Sessions

5

When exceeded

Oldest session revoked automatically.

Configuration must remain flexible.

---

# 115. Last Activity

Every authenticated request updates

last_activity

This enables

Session Timeout

Idle Timeout

Security Monitoring

Dashboard Statistics

---

# 116. Idle Timeout

If no activity occurs for configurable duration

Example

30 Minutes

↓

Automatically revoke session

↓

Require login again

---

# 117. Device Management Overview

Every successful login registers a device.

A device represents

Browser

Operating System

IP Address

User Agent

Fingerprint

Trusted Status

Devices allow users to manage their logged-in locations.

---

# 118. Device APIs

GET

/api/devices

Return all registered devices.

---

GET

/api/devices/{id}

Return device details.

---

PATCH

/api/devices/{id}/trust

Mark as trusted.

---

PATCH

/api/devices/{id}/untrust

Remove trusted status.

---

DELETE

/api/devices/{id}

Remove device.

---

# 119. Device Information

Store

Device UUID

Browser

Browser Version

Operating System

Operating System Version

IP Address

User Agent

Device Name

Fingerprint

Trusted Status

First Login

Last Login

Last Activity

Created At

Updated At

---

# 120. Device Fingerprinting

Create device fingerprint using

Browser

OS

Platform

Timezone

Language

Screen Resolution

User Agent

Hash fingerprint before storage.

Never store raw fingerprint.

---

# 121. Trusted Devices

Trusted devices reduce future verification requirements.

Users may

View Trusted Devices

Remove Trusted Devices

Rename Trusted Devices

Administrators may revoke trusted devices.

---

# 122. Login History

Maintain login history.

Store

Timestamp

IP Address

Browser

Operating System

Login Result

Failure Reason

Session ID

Device ID

History must be searchable.

---

# 123. Audit Logging Overview

Every important action in the system must create an audit log.

Audit logs are immutable.

Never update existing audit records.

Never delete audit records.

---

# 124. Actions to Audit

Authentication

Login

Logout

Refresh Token

Signup

Password Change

Password Reset

Challenge Generated

Challenge Used

Challenge Expired

---

Users

Created

Updated

Deleted

Restored

Activated

Deactivated

---

Roles

Created

Updated

Deleted

Assigned

Removed

---

Permissions

Created

Updated

Deleted

Granted

Revoked

Override Added

Override Removed

---

Sessions

Created

Revoked

Expired

Removed

---

Devices

Registered

Trusted

Untrusted

Removed

---

Security

Permission Denied

Account Locked

Account Unlocked

Failed Login

Rate Limit Triggered

---

# 125. Audit Database Fields

Audit UUID

Actor User

Target User

Module

Action

Resource

Description

Previous Value

New Value

Session UUID

Device UUID

IP Address

User Agent

Timestamp

Success

Metadata JSON

---

# 126. Audit Rules

Every audit record

Immutable

Timestamp in UTC

Include actor

Include target

Include IP

Include Session

Include Device

Include Action

Never store passwords.

Never store decrypted values.

Never store private keys.

---

# 127. Security Events

Maintain security event logs.

Examples

Repeated Login Failures

Account Lock

Challenge Replay Attempt

Expired Challenge Usage

JWT Tampering

Permission Escalation Attempt

Refresh Token Reuse

Session Hijacking Detection

These events should also create audit records.

---

# 128. Session Validation

Every authenticated request validates

JWT

↓

Session Exists

↓

Session Active

↓

Session Not Revoked

↓

User Active

↓

Password Version

↓

Continue Request

Otherwise

401 Unauthorized

---

# 129. Repository Responsibilities

Session Repository

Create

Update

Revoke

Delete

Find

Search

Cleanup

---

Device Repository

Register

Update

Trust

Untrust

Delete

Search

---

Audit Repository

Insert

Bulk Insert

Search

Export

Never modify audit records.

---

# 130. Service Responsibilities

Session Service

Create Session

Revoke Session

Logout

Logout All

Update Activity

Cleanup

---

Device Service

Register Device

Update Device

Trust Device

Remove Device

Fingerprint

---

Audit Service

Create Log

Security Event

Bulk Logs

Export Logs

---

# 131. Performance Requirements

Index

Session ID

User ID

Device ID

Created At

Last Activity

Audit Timestamp

Support millions of records.

Avoid full table scans.

Support future partitioning.

---

# 132. Frontend Requirements

Pages

Active Sessions

Session Details

Device Management

Trusted Devices

Login History

Audit Logs (Admin)

Requirements

Material UI

Responsive

Session Cards

Device Icons

Location Indicator

Search

Filter

Pagination

Confirmation Dialog

Loading Skeleton

Professional Dashboard

---

# 133. Security Rules

Never expose

Refresh Token

JWT Secret

Private Key

Session Secret

Internal Metadata

Always hash refresh tokens before storing.

Always compare hashes securely.

---

# 134. Error Handling

Custom Exceptions

SessionNotFoundException

SessionExpiredException

SessionRevokedException

DeviceNotFoundException

TrustedDeviceException

AuditInsertException

ConcurrentSessionLimitException

Return standardized API responses.

---

# 135. Acceptance Criteria

✓ Session CRUD works.

✓ Login creates session.

✓ Logout revokes session.

✓ Logout All works.

✓ Active Sessions visible.

✓ Login History maintained.

✓ Devices tracked.

✓ Trusted Devices supported.

✓ Device Fingerprinting works.

✓ Audit Logs generated.

✓ Security Events generated.

✓ Refresh Token securely stored.

✓ Refresh Token rotation works.

✓ Session timeout works.

✓ Idle timeout works.

✓ Concurrent session control works.

✓ Async implementation.

✓ Clean Architecture.

✓ Repository Pattern.

✓ SOLID Principles.

✓ DRY Principles.

✓ Production-grade comments.

✓ Unit Tests pass.

✓ Integration Tests pass.

✓ Security Tests pass.

---

END OF PART 2.5


# PART 2.6 – API Standards, Error Handling, Validation & Engineering Guidelines

---

# 136. Overview

Every API in the Hospital Management System must follow a single, consistent engineering standard.

No module may implement its own response format, exception handling, validation logic, or logging mechanism.

All common functionality must be centralized and reusable.

The objectives are:

- Consistent API behavior
- Clean architecture
- Zero code duplication
- Production-grade security
- Easy maintenance
- Predictable frontend integration
- High performance

---

# 137. API Design Principles

Every API must follow RESTful conventions.

Use nouns for resources.

Examples:

GET    /users
GET    /users/{id}
POST   /users
PUT    /users/{id}
PATCH  /users/{id}
DELETE /users/{id}

Avoid verbs in endpoints.

❌ /createUser

✅ /users

Use plural resource names.

---

# 138. HTTP Status Codes

Use standard HTTP status codes only.

200 OK

201 Created

202 Accepted

204 No Content

400 Bad Request

401 Unauthorized

403 Forbidden

404 Not Found

409 Conflict

422 Validation Error

429 Too Many Requests

500 Internal Server Error

503 Service Unavailable

Never return 200 for failures.

---

# 139. Standard API Response

Every API must return exactly one response structure.

## Success Response

```json
{
  "success": true,
  "message": "User created successfully.",
  "data": {},
  "errors": null,
  "meta": {
    "timestamp": "2026-01-10T10:00:00Z",
    "request_id": "uuid"
  }
}
```

## Failure Response

```json
{
  "success": false,
  "message": "Validation failed.",
  "data": null,
  "errors": {
    "email": [
      "Email already exists."
    ]
  },
  "meta": {
    "timestamp": "2026-01-10T10:00:00Z",
    "request_id": "uuid"
  }
}
```

Never expose stack traces.

Never expose SQL errors.

Never expose internal exception messages.

---

# 140. Request Validation

Use Pydantic v2 for every request.

Validate:

- Required fields
- Data types
- Length
- Regex
- Enum values
- UUID
- Email
- Phone
- Dates
- Numeric ranges

Business validation belongs to the Service layer.

Schema validation belongs to Pydantic.

---

# 141. Input Sanitization

Sanitize all user input.

Trim whitespace.

Normalize email to lowercase.

Normalize phone numbers.

Reject:

- HTML tags
- Script tags
- Embedded JavaScript
- SQL injection payloads
- Null bytes
- Invalid Unicode

Never trust client input.

---

# 142. Exception Handling

Use one global exception handler.

Create custom exceptions for business logic.

Examples:

ValidationException

AuthenticationException

AuthorizationException

ResourceNotFoundException

ConflictException

BusinessRuleException

RateLimitException

DatabaseException

UnexpectedException

Do not raise generic Exception in application code.

---

# 143. Error Codes

Every business error should have a unique error code.

Examples:

AUTH_001

Invalid credentials

AUTH_002

Account locked

USER_001

Duplicate email

USER_002

User not found

ROLE_001

Role not found

PERM_001

Permission denied

Codes must remain stable.

---

# 144. Logging Standards

Use structured JSON logging.

Log levels:

DEBUG

INFO

WARNING

ERROR

CRITICAL

Log:

- Request ID
- User ID
- Session ID
- IP Address
- HTTP Method
- Endpoint
- Response Time
- Status Code

Never log:

- Passwords
- JWT Secrets
- Private Keys
- Refresh Tokens
- Decrypted Data

---

# 145. Request Correlation

Every request must receive a unique Request ID.

The Request ID should:

- Be generated automatically
- Be returned in the response
- Be included in logs
- Be included in audit records

This enables end-to-end tracing.

---

# 146. Rate Limiting

Apply rate limiting globally.

Suggested defaults:

Authentication APIs:
2 requests/second

Sensitive APIs:
1 request/second

General APIs:
5 requests/second

Dashboard:
10 requests/second

Burst limits configurable.

Return:

429 Too Many Requests

Include Retry-After header.

---

# 147. Security Headers

Automatically include:

Strict-Transport-Security

X-Content-Type-Options

X-Frame-Options

Referrer-Policy

Permissions-Policy

Content-Security-Policy

Remove unnecessary headers.

Hide server information.

---

# 148. CORS Policy

Allow only configured frontend origins.

Do not use:

*

Allow credentials only when required.

Restrict methods.

Restrict headers.

Environment-specific configuration.

---

# 149. Authentication Standards

All protected APIs require:

1. Valid JWT

2. Active Session

3. Active User

4. Permission Check

Never rely solely on JWT validity.

---

# 150. Pagination Standard

Every list API supports:

page

page_size

sort_by

sort_order

search

filters

Response:

```json
{
  "items": [],
  "pagination": {
    "page": 1,
    "page_size": 20,
    "total_records": 250,
    "total_pages": 13,
    "has_next": true,
    "has_previous": false
  }
}
```

---

# 151. Filtering Standard

Dynamic filtering supported.

Example:

```json
{
  "filters": {
    "status": {
      "operator": "eq",
      "value": "ACTIVE"
    },
    "created_at": {
      "operator": "gte",
      "value": "2026-01-01"
    }
  },
  "apply_all_filters": true
}
```

Operators:

eq

neq

gt

gte

lt

lte

contains

startswith

endswith

in

between

is_null

---

# 152. Sorting Standard

Allow sorting only on whitelisted fields.

Reject unknown fields.

Support:

ASC

DESC

Multiple sort fields.

---

# 153. Async Standards

Every:

Router

Dependency

Middleware

Repository

Service

Database call

must use async/await.

Never block the event loop.

---

# 154. Database Standards

Use PostgreSQL.

Use Async SQLAlchemy.

Use UUID primary keys.

Use soft delete.

Use created_at

updated_at

created_by

updated_by

where applicable.

Use indexes for frequently queried fields.

---

# 155. Repository Pattern

Repositories perform only database operations.

No business logic.

No permission checks.

No validation.

---

# 156. Service Layer

Business logic belongs only here.

Responsibilities:

Validation

Permission orchestration

Transactions

Audit logging

Email triggers (future)

Notifications (future)

Never write SQL in services.

---

# 157. Router Layer

Routers should only:

Receive request

Call service

Return response

Nothing else.

No business logic.

---

# 158. Dependency Injection

Use FastAPI dependency injection for:

Database

Current user

Current session

Permission checks

Configuration

Repositories

Services

Avoid global state.

---

# 159. Code Quality Standards

Follow:

SOLID

DRY

KISS

Clean Architecture

Repository Pattern

Service Layer Pattern

Dependency Injection

Meaningful naming

No duplicated logic.

---

# 160. Documentation

Every public function must include:

Purpose

Arguments

Returns

Raises

Complex logic must include explanatory comments.

Generate OpenAPI documentation.

---

# 161. Testing Standards

Every module requires:

Unit Tests

Integration Tests

Security Tests

Validation Tests

Permission Tests

Authentication Tests

Minimum target:

90% coverage.

---

# 162. Performance Standards

Target response time:

Simple API:
<100 ms

CRUD:
<200 ms

Complex Search:
<500 ms

Avoid N+1 queries.

Use pagination.

Use indexes.

Prepare for Redis caching.

---

# 163. Configuration Management

Use environment variables.

Never hardcode:

Secrets

Passwords

Database URLs

JWT Keys

RSA Keys

API Keys

Provide:

.env.example

Document every variable.

---

# 164. Security Checklist

Every release must verify:

✓ Authentication

✓ Authorization

✓ Session validation

✓ Rate limiting

✓ Input validation

✓ Output encoding

✓ SQL injection protection

✓ XSS protection

✓ Secure password storage

✓ RSA challenge flow

✓ JWT rotation

✓ Audit logging

✓ Sensitive data masking

✓ Secure headers

✓ Dependency updates

---

# 165. Production Acceptance Criteria

The backend is considered production-ready only if:

✓ REST standards followed.

✓ Standard response format used everywhere.

✓ Global exception handler implemented.

✓ Global validation implemented.

✓ Structured logging enabled.

✓ Request IDs generated.

✓ Rate limiting enabled.

✓ Security headers enabled.

✓ Async architecture throughout.

✓ Repository pattern enforced.

✓ Service layer enforced.

✓ No duplicated business logic.

✓ Pydantic v2 validation used.

✓ PostgreSQL async integration completed.

✓ OpenAPI documentation generated.

✓ Unit tests pass.

✓ Integration tests pass.

✓ Security tests pass.

✓ Code is fully documented.

✓ Ready for future module expansion without refactoring.

---

END OF PART 2.6


