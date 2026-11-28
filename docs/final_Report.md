Independent University, Bangladesh
CSE309 Web Application & Internet

Final Project Submission Report
Submitted by:
Name: Nusrat Jahan Nupur
Student ID: 221094
Section: 06
Team Number: Write the team number assigned by the instructor here



Project Title: Sugar Bloom Bakery
Vercel URL: https://sugar-bloom-bakery-h3gowu8z5-nusrat10-cell.vercel.app/
GitHub Repository: https://github.com/nusrat10-cell/sugar-bloom-bakery



Submitted To:
Sayef Reyadh
Adjunct Lecturer
Department of Computer Science & Engineering
Independent University, Bangladesh


Semester: Autumn 2026
Date of Submission: Write the submission date here




Table of Contents
Executive Summary
Part A. Product Requirements (PRD)
Part B. Software Requirements (SRS)
Part C. Technical Design (TDD)
Part D. Evidence: Screenshots of the Running Application
Part E. Project Management and Conclusion
Appendix. Test Accounts and Video Demo

1. Executive Summary
1.1 Project Overview
Sugar Bloom Bakery is a full-stack, role-secured bakery catalog, inventory, and collaborative product management web application designed for artisanal bakery staff, team leads, and store administrators. Authenticated bakers and staff members can create, inspect, update, and organize bakery items either as personal records or within shared team groups, while administrators enforce platform governance, manage user roles, revoke active sessions, inspect audit trails, and export operational records. The technology stack consists of a React 18 with TypeScript (Vite) single-page frontend hosted on Vercel, a FastAPI (Python) RESTful backend, and a hosted PostgreSQL database on Supabase.
1.2 What Was Built Since the Mid-Assessment
JWT Authentication with Refresh and Logout: Implemented peppered password hashing (security.py), short-lived JWT access tokens, refresh token rotation, active session tracking, and server-side session revocation upon logout or account ban.
Role-Based Access Control (Roles, Ownership, and Group Permissions): Engineered a centralized FastAPI dependency module (rbac.py) enforcing role checks (admin vs. user), strict record ownership verification, and fine-grained group permissions (create, update, assign).
Admin Dashboard (Users, Content, Activity Log, Security View, Exports): Delivered administrative controls in App.tsx and backend admin endpoints supporting user search/filtering, ban/unban workflows, role promotion/demotion, session revocation, content moderation, security monitoring, and filtered CSV exports.
Audit Logging, Brute-Force Protection, and Deployment on Vercel: Added persistent audit trail recording (audit.py), login rate-limiting/lockout safeguards, CORS origin restrictions (config.py), and production frontend deployment on Vercel.



1.3 Live Links
Resource (Table 1)
URL / Location
Notes
GitHub Repository
https://github.com/nusrat10-cell/sugar-bloom-bakery
Active development branch: feature/product-management
Vercel Frontend
https://sugar-bloom-bakery-h3gowu8z5-nusrat10-cell.vercel.app/
Production React + TypeScript single-page application
Backend API Base URL
https://sugar-bloom-bakery-1.onrender.com/
FastAPI REST service connected to Supabase PostgreSQL
API Documentation
https://sugar-bloom-bakery-1.onrender.com/
Interactive OpenAPI / Swagger UI specification


[Table 1: links]
A2. Users and Roles
Role (Table 2)
Who They Are
Main Tasks
What They Must Never Be Able To Do
Visitor
Unauthenticated person accessing the public login or registration screen.
Register a new user account or authenticate with valid email and password credentials.
Read, create, update, or delete any bakery items, groups, user profiles, sessions, or audit logs.
User
Authenticated bakery staff member or baker with standard privileges.
Create personal bakery items, view accessible items, edit/delete own items, manage own profile/password, and revoke own sessions.
Modify or delete another user's private items, access admin endpoints, ban users, or view system-wide audit logs.
Group Member
Authenticated user added to a shared bakery team group (e.g., Cake & Pastry Team).
View group-assigned items and perform create, update, or assign actions explicitly granted by the group owner.
Perform group actions not granted to their membership, delete the group, or remove the group owner.
Group Owner
Authenticated user who created a bakery team group.
Manage group membership, assign member permissions (create, update, assign), and oversee all items linked to the group.
Escalate their own system role to Admin or access private items belonging to unrelated groups.
Admin
System administrator or bakery operations manager.
View system statistics, search/filter users, ban/unban users, promote/demote standard users, revoke sessions, moderate content, view audit logs, and export CSVs.
Ban another Admin account, demote or change their own Admin role, or bypass audit logging on administrative actions.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 3 of 24
A3. Goals and Success Measures
Goal ID (Table 3)
Product / Security Goal
Measurable Success Criterion
G-01
Strict Cross-User Data Isolation (Security)
100% of unauthorized requests by a user to read, update, or delete another user's private bakery item return HTTP 403 Forbidden or 404 Not Found.
G-02
Short-Lived & Immediately Revocable Sessions (Security)
Access tokens expire within 15 minutes; revoking a session or banning a user causes the very next API request to fail with HTTP 401 or 403 within < 1 second.
G-03
Protected Credential Storage (Security)
0 plaintext passwords stored in the database or repository; 100% of passwords hashed with bcrypt combined with server-side PASSWORD_PEPPER.
G-04
Low-Latency Bakery Catalog Operations
Authenticated item creation, filtering (All Accessible Items vs. My Items Only), and paginated table queries complete in under 300 ms p95.
G-05
Complete Administrative Auditability
100% of login failures, role changes, user bans, session revocations, and CSV exports are recorded in the audit log with actor, action, and timestamp.

A4. Scope and Non-Goals
In Scope: Email/password signup and login with peppered bcrypt hashing; JWT access token issuance and refresh token rotation; session listing and individual/bulk revocation; server-side RBAC with ownership and group permissions (create, update, assign); bakery product catalog CRUD (name, category, price, stock, description, group assignment); admin dashboard (overview stats, user search/filter, ban/unban, role management, content moderation, security view, audit logs, and CSV export); and Vercel deployment.
Out of Scope: Customer-facing online checkout and payment gateway processing (Stripe/SSLCommerz) because this system targets internal bakery product and role governance; real-time WebSocket kitchen display notifications; and automated supplier purchase-order emails.
Assumptions and Constraints: Users access the application via modern evergreen browsers (Chrome, Edge, Firefox) with JavaScript and cookies enabled; free-tier cloud hosting (Vercel and Supabase) imposes connection pooling and cold-start limits; all development and testing operate within the CSE309 semester schedule.
CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 4 of 24
A5. User Stories
ID (Table 4)
User Story (As a <role>, I want <action>, so that <benefit>)
Area
US-01
As a Visitor, I want to register an account with my email, username, full name, and a strong password, so that I can securely access the bakery system.
Authentication
US-02
As a User, I want my expired access token to refresh automatically using my valid refresh session, so that I stay signed in without re-entering my password every few minutes.
Authentication
US-03
As a User, I want to view my active login sessions and revoke any unrecognized session, so that I can protect my account if I forget to log out on a shared terminal.
Authentication
US-04
As a User, I want to create bakery items with name, category, price, stock, and description, so that my daily baked goods are tracked in the catalog.
Domain CRUD
US-05
As a User, I want to switch between "All Accessible Items" and "My Items Only", so that I can focus on my own items or review shared team items.
RBAC / Ownership
US-06
As a Group Owner, I want to create a bakery team group and grant specific create, update, or assign permissions to members, so that my team collaborates safely.
Group RBAC
US-07
As a Group Member without update permission, I want the system to block unauthorized edits on group items, so that accidental price or stock changes are prevented.
Group RBAC
US-08
As an Admin, I want to search and filter users by role or ban status, so that I can quickly locate staff accounts during operational reviews.
Admin Dashboard
US-09
As an Admin, I want to ban a compromised or policy-violating user with a written reason and immediately invalidate their tokens, so that unauthorized access stops at once.
Admin / Security
US-10
As an Admin, I want to inspect filtered audit logs and export user or activity records to CSV, so that I can maintain compliance and offline bakery reports.
Admin / Audit



Part B. Software Requirements (SRS)
B1. Introduction
This Software Requirements Specification (SRS) defines the functional, non-functional, access-control, and verification requirements for Sugar Bloom Bakery. It is intended for the CSE309 course instructor, evaluators, and developers maintaining the codebase.
Term
Definition in Sugar Bloom Bakery
JWT (JSON Web Token)
Compact, URL-safe signed token (RFC 7519) carrying claims (sub, role, iat, exp) signed with HS256 to authenticate API requests.
Access Token
Short-lived JWT (15-minute lifetime) sent in the HTTP Authorization: Bearer <token> header for protected endpoints.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 5 of 24
Term
Definition in Sugar Bloom Bakery
Refresh Token
Longer-lived credential (7-day lifetime) stored securely and rotated on each refresh call to issue a new access token while invalidating the prior refresh token.
RBAC
Role-Based Access Control combined with resource ownership and group-level permission flags enforced server-side in backend/rbac.py.
Role & Permission
A Role (user, admin) defines system-wide authority; a Permission (create, update, assign) defines allowed actions within a shared group.
Audit Log
Append-only database table (audit_logs) populated by backend/audit.py recording actor ID, event type, target entity, metadata, and UTC timestamp.

References: RFC 7519 (JSON Web Token), OWASP Application Security Verification Standard (ASVS v4.0), FastAPI Security & Dependency Injection Documentation, and Supabase PostgreSQL Documentation.

B2. Functional Requirements
Authentication & Session Management (FR-AUTH)
Req. ID (Table 5)
Requirement Specification
FR-AUTH-01
The system shall allow visitors to register a new account by providing a unique email, unique username, full name, and a password of at least 8 characters.
FR-AUTH-02
The system shall hash all user passwords using bcrypt combined with a server-side secret PASSWORD_PEPPER before persisting to PostgreSQL.
FR-AUTH-03
The system shall authenticate users via email and password and issue a signed JWT access token containing sub, role, iat, and exp (15-minute lifetime).
FR-AUTH-04
The system shall issue a refresh token on login and rotate it upon every refresh request, invalidating the previously used refresh token.
FR-AUTH-05
The system shall reject reuse of an already-rotated or revoked refresh token with HTTP 401 Unauthorized and log a security event.
FR-AUTH-06
The system shall allow an authenticated user to log out, immediately revoking their active refresh session in the database.
FR-AUTH-07
The system shall allow authenticated users to list their active sessions and revoke any individual session by session ID.
FR-AUTH-08
The system shall enforce brute-force lockout protection by temporarily blocking login attempts after 5 consecutive failed logins from the same account or IP.
FR-AUTH-09
The system shall allow authenticated users to update their profile details (full name/username) and change their password after verifying their current password.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 6 of 24
Role-Based Access Control, Ownership & Groups (FR-RBAC)
Req. ID (Table 6)
Requirement Specification
FR-RBAC-01
The system shall assign the default role user to every newly registered account and support the elevated admin role.
FR-RBAC-02
The system shall enforce all authentication, role, ownership, and group permission checks server-side via reusable FastAPI dependencies in rbac.py.
FR-RBAC-03
The system shall restrict modification or deletion of personal bakery items strictly to the item's owner (owner_id == current_user.id) or an Admin.
FR-RBAC-04
The system shall allow authenticated users to create bakery groups, automatically designating the creator as the group owner.
FR-RBAC-05
The system shall allow a group owner to add members and grant or revoke granular group permissions (can_create, can_update, can_assign).
FR-RBAC-06
The system shall restrict group deletion and member permission updates exclusively to the group owner.
FR-RBAC-07
The system shall prevent an Admin from banning their own account or changing their own role.
FR-RBAC-08
The system shall reject any request from a banned user on the very next API call with HTTP 403 Forbidden, even if their JWT access token has not yet expired.

Admin Dashboard & Governance (FR-ADM)
Req. ID (Table 7)
Requirement Specification
FR-ADM-01
The system shall provide an Admin overview endpoint returning total users, active sessions, banned accounts, total bakery items, and recent security alerts.
FR-ADM-02
The system shall allow Admins to list all users with search by email/username/name, filtering by role or ban status, and pagination.
FR-ADM-03
The system shall allow Admins to inspect a user's detailed profile, active sessions, and recent audit activity.
FR-ADM-04
The system shall allow Admins to ban a non-admin user with a mandatory ban reason (revoking all active sessions) and unban previously banned users.
FR-ADM-05
The system shall allow Admins to promote a user to admin or demote another user, and revoke any user's active session.
FR-ADM-06
The system shall allow Admins to perform bulk moderation actions (such as bulk delete or bulk unassign) on bakery items and report affected and skipped counts.
FR-ADM-07
The system shall allow Admins to query filtered audit logs and security telemetry (failed logins grouped by IP and account) and export filtered views to CSV.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 7 of 24
Bakery Domain Features (FR-DOMAIN)
Req. ID (Table 8)
Requirement Specification
FR-DOM-01
The system shall allow authenticated users to create bakery products specifying name, category, price, stock, description, and optional group_id.
FR-DOM-02
The system shall validate that product price is non-negative and stock is a non-negative integer before saving.
FR-DOM-03
The system shall allow users to filter visible products between "All Accessible Items" (own + accessible group items) and "My Items Only".
FR-DOM-04
The system shall allow authorized users to update stock levels, pricing, descriptions, or group assignment of permitted bakery items and delete owned items.

B3. Non-Functional Requirements
Category (Table 9)
NFR ID
Measurable Requirement
Security
NFR-SEC-01
All secrets (JWT_SECRET, PASSWORD_PEPPER, database credentials) shall be loaded exclusively from environment variables and never committed to Git.
Security
NFR-SEC-02
Authentication endpoints shall return generic error messages (e.g., "Invalid email or password") without revealing whether an email exists.
Performance
NFR-PERF-01
All list endpoints (items, users, audit logs) shall enforce pagination (default limit 20, max 100) and respond within 300 ms under normal load.
Usability
NFR-USE-01
The React frontend shall adapt responsively across desktop (1400px) and mobile (< 768px) viewports and display clear loading and error banners.
Reliability
NFR-REL-01
All user accounts, bakery items, refresh sessions, and audit logs shall persist in Supabase PostgreSQL across server restarts and redeployments.
Maintainability
NFR-MNT-01
Authorization logic shall be consolidated inside backend/rbac.py and verified by an automated pytest suite covering auth, RBAC, and admin rules.

B4. Roles and Permission Matrix
Endpoint Group (Table 10)
Visitor
User
Group Member
Group Owner
Admin
Auth: Signup & Login (/auth/signup, /auth/login)
Yes
Yes
Yes
Yes
Yes
Auth: Refresh, Logout & Profile (/auth/refresh, /auth/me)
No
Own
Own
Own
Own
Sessions: List & Revoke Own Sessions (/auth/sessions)
No
Own
Own
Own
Yes (All)
Bakery Items: Read Accessible Items (GET /items)
No
Own
Own + Group
Own + Group
Yes (All)

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 8 of 24
Endpoint Group (Table 10)
Visitor
User
Group Member
Group Owner
Admin
Bakery Items: Create / Update / Delete (/items)
No
Own
By Group Perm.
Own + Group
Yes (All)
Groups: Manage Members & Permissions (/groups/{id})
No
No
Read Only
Own Group
Read / Moderate
Admin: Users, Bans, Roles, Audit, CSV (/admin/*)
No
No
No
No
Yes


Group Permission / Rule (Tables 11 & 12)
Scope & Enforcement Details
can_create (Group Permission)
Allows a Group Member to create new bakery items linked to that group_id.
can_update (Group Permission)
Allows a Group Member to edit price, stock, or description of existing items inside that group.
can_assign (Group Permission)
Allows a Group Member to assign or reassign personal items into that shared group.
Group Owner-Only Actions
Only the Group Owner can add/remove members, toggle can_create/can_update/can_assign, or delete the group.
Admin Self-Protection Rules
An Admin cannot ban another Admin account (returns 403) and cannot change or demote their own role (returns 403).
System Admin Rights Inside Groups
A system Admin can view and moderate group items for compliance, but has no implicit group ownership privileges unless added.













B5. Use Cases



UC ID (Table 13)
Actor & Preconditions
Main Flow & Error / Alternative Flows
Postconditions
UC-01: Log In & Refresh
Actor: Visitor/User.
Pre: Registered, unbanned account exists.
1. User submits email + password to POST /auth/login.
2. Server verifies peppered bcrypt hash and returns access + refresh tokens.
3. On 401 expiry, client calls POST /auth/refresh.
Alt/Err: Wrong password → 401; Banned user → 403; Lockout → 429.
Authenticated session active; login event written to audit log.
UC-02: Create Bakery Item
Actor: User.
Pre: Valid JWT access token.
1. User fills name, category, price, stock, description, optional group.
2. Client sends POST /items.
3. Server checks group can_create (if group set) and inserts row.
Alt/Err: Negative price/stock → 422; Lacks group perm → 403.
Item stored with owner_id = current_user.id; audit recorded.
UC-03: Change Member Permissions
Actor: Group Owner.
Pre: User owns target group.
1. Owner sends PATCH /groups/{id}/members/{uid} with flags.
2. Server verifies group.owner_id == current_user.id.
3. Updates can_create, can_update, can_assign.
Alt/Err: Non-owner caller → 403 Forbidden.
Updated member permissions apply immediately on next request.
UC-04: Denied Action (RBAC)
Actor: User.
Pre: Item owned by another user.
1. User sends PUT /items/{other_id}.
2. rbac.py checks ownership and group update permission.
3. Check fails and raises HTTP 403 Forbidden.
Alt/Err: Frontend displays error alert; no DB mutation occurs.
Target item remains unchanged; denied attempt logged.
UC-05: Ban User
Actor: Admin.
Pre: Target user is not an Admin.
1. Admin submits POST /admin/users/{uid}/ban with reason.
2. Server sets is_banned = true and revokes all user sessions.
Alt/Err: Target is Admin or self → 403 Forbidden.
Target user rejected with 403 on next request; audit logged.
UC-06: Read Audit Log
Actor: Admin.
Pre: Admin authenticated.
1. Admin opens Activity Log and applies action/user filters.
2. Client calls GET /admin/audit-logs.
3. Server returns paginated events; Admin may click Export CSV.
Alt/Err: Non-admin caller → 403 Forbidden.
Filtered audit trail displayed or downloaded as CSV.



B6. Acceptance Criteria
AC ID (Table 14)
Given (Initial Context)
When (Action)
Then (Expected Outcome)
AC-01
A user holds a JWT access token whose exp timestamp has passed.
The user sends GET /items with that expired Bearer token.
The API rejects the request with HTTP 401 Unauthorized.
AC-02
A client modifies a single character in the JWT payload or signature.
The client sends any authenticated request with the tampered token.
Signature verification fails and the API returns HTTP 401 Unauthorized.
AC-03
user1 owns a private bakery item (group_id = null).
user2 sends GET /items/{id} or DELETE /items/{id}.
The API denies access with HTTP 403 Forbidden (or 404) and returns no private data.
AC-04
user2 is a Group Member with can_update = false.
user2 sends PATCH /items/{group_item_id} to alter the price.
The RBAC dependency blocks the write and returns HTTP 403 Forbidden.
AC-05
user1 is currently logged in with an unexpired access token, and an Admin bans user1.
user1 immediately sends any API request using that token.
get_current_user reads is_banned == true from DB and rejects with HTTP 403 Forbidden.
AC-06
admin1 and admin2 both hold the admin role.
admin1 sends POST /admin/users/{admin2_id}/ban.
The endpoint enforces admin self-protection and returns HTTP 403 Forbidden.

B7. Traceability Matrix
Req. ID (Table 15)
Endpoint / Frontend Screen
Automated Test Case
Screenshot
FR-AUTH-01, 02
POST /auth/signup • Auth Signup View
test_signup_hashes_with_pepper
S1
FR-AUTH-03, 04, 05
POST /auth/login, POST /auth/refresh
test_token_expiry_and_refresh_rotation
S7, S8
FR-AUTH-06, 07
POST /auth/logout, DELETE /auth/sessions/{id}
test_session_list_and_revoke
S4

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 11 of 24
Req. ID (Table 15)
Endpoint / Frontend Screen
Automated Test Case
Screenshot
FR-AUTH-08
POST /auth/login (Lockout Counter)
test_brute_force_lockout_after_5_failures
S16
FR-AUTH-09
PATCH /auth/me, POST /auth/change-password
test_change_password_rejects_wrong_current
S3
FR-RBAC-01..03
backend/rbac.py • GET/PUT/DELETE /items
test_user_cannot_access_other_private_item
S2, S6
FR-RBAC-04..06
/groups • Group Management View
test_group_permission_matrix
S5
FR-RBAC-07, 08
get_current_user • Admin Ban Endpoint
test_banned_user_rejected_next_request
S9, S13
FR-ADM-01..07
/admin/* • Admin Dashboard Tabs
test_admin_rules_and_csv_export
S10–S17
FR-DOM-01..04
/items • Bakery Catalog Form & Cards
test_bakery_item_crud_and_filters
S2, S14

Part C. Technical Design (TDD)
C1. Technology Stack
Component (Table 16)
Technology
Version
Reason for Choosing
Frontend Framework
React + TypeScript (Vite)
React 18 / TS 5
Strong static typing for auth state and API contracts with fast Vite bundling.
UI Styling
Custom CSS3 (index.css)
CSS3
Zero-overhead custom bakery palette (#894e3f, #c37960, #f0d7a7) and responsive grids.
Backend Framework
FastAPI (Python + Uvicorn)
Python 3.11 / FastAPI 0.110+
Automatic Pydantic request validation, OpenAPI docs, and clean Depends RBAC injection.
Database & Client
Supabase (PostgreSQL)
PostgreSQL 15
Managed relational storage with foreign keys, indexing, and instant SQL inspection.
Password Hashing
bcrypt + PASSWORD_PEPPER
bcrypt 4.x
Adaptive work-factor password hashing hardened against offline database dumps.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 12 of 24
Component (Table 16)
Technology
Version
Reason for Choosing
JWT Library
PyJWT / python-jose
HS256
Standard RFC 7519 token signing and expiration/signature verification.
Testing & Hosting
pytest + Vercel
pytest 8.x
Automated API/RBAC regression tests and global HTTPS CDN hosting via Vercel.

C2. System Architecture
Arrow 1 (Browser → FastAPI via Access Token Header): The React client attaches Authorization: Bearer <access_token> on every authenticated REST call so the backend can verify identity without server-side session state per lookup.
Arrow 2 (Refresh Flow): When an access token expires (401), the browser sends its refresh credential to /auth/refresh to rotate the session and obtain a fresh 15-minute access token.
Arrow 3 (FastAPI → Supabase PostgreSQL): Backend modules (database.py, rbac.py) execute parameterized queries to fetch fresh user ban/role flags and enforce owner/group filtering in SQL.
Arrow 4 (FastAPI → Audit Log): Security-critical mutations (logins, failed attempts, bans, role updates, bulk moderation) call audit.py to write immutable audit entries.
C3. Backend and Frontend Structure
backend/                          frontend/
├── config.py   (Env & CORS)      ├── package.json
├── database.py (DB client)       ├── vite.config.ts
├── security.py (JWT & bcrypt)    └── src/
├── rbac.py     (Role/Owner/Grp)      ├── main.tsx        (Entry)
├── audit.py    (Audit logging)       ├── api.ts          (Fetch + 401 refresh)
├── seed.py     (Demo seeding)        ├── AuthContext.tsx (Auth state & guards)
└── main.py     (API routes)          ├── App.tsx         (UI, CRUD & Admin)
                                      └── index.css       (Bakery theme)


On the backend, config.py centralizes environment variables, security.py isolates cryptographic hashing and JWT encoding/decoding, rbac.py provides reusable FastAPI dependencies for roles, ownership, and group checks, and audit.py handles structured event logging. On the frontend, api.ts wraps fetch with automatic Bearer header injection and single-retry refresh logic, AuthContext.tsx stores user/token state and route guards, and App.tsx renders the auth view, bakery item dashboard, and role-gated Admin panel.
C4. Data Model


Table (Tables 17–22)
Columns, Types, Keys & Constraints
Storage Purpose
users
id (UUID PK), email (VARCHAR UNIQUE NOT NULL), username (VARCHAR UNIQUE), full_name (VARCHAR), password_hash (TEXT NOT NULL), role (VARCHAR DEFAULT 'user'), is_banned (BOOLEAN DEFAULT false), ban_reason (TEXT), created_at (TIMESTAMPTZ)
Stores user credentials, role tier (user/admin), and immediate ban state.
refresh_sessions
id (UUID PK), user_id (UUID FK → users.id ON DELETE CASCADE), token_hash (TEXT UNIQUE), user_agent (TEXT), ip_address (VARCHAR), is_revoked (BOOLEAN DEFAULT false), expires_at (TIMESTAMPTZ), created_at (TIMESTAMPTZ)
Tracks active login sessions and supports refresh token rotation and revocation.
groups
id (UUID PK), name (VARCHAR NOT NULL), description (TEXT), owner_id (UUID FK → users.id), created_at (TIMESTAMPTZ)
Represents collaborative bakery teams (e.g., Cake Team, Bread Shift).
group_members
group_id (UUID PK/FK → groups.id), user_id (UUID PK/FK → users.id), can_create (BOOL), can_update (BOOL), can_assign (BOOL)
Composite-key join table storing per-member permissions inside a group.
bakery_items
id (UUID PK), name (VARCHAR NOT NULL), category (VARCHAR), price (NUMERIC(10,2) CHECK >= 0), stock (INT CHECK >= 0), description (TEXT), owner_id (UUID FK → users.id), group_id (UUID FK → groups.id NULLABLE), created_at (TIMESTAMPTZ)
Stores personal (group_id IS NULL) and group-shared bakery products.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 14 of 24
Table (Tables 17–22)
Columns, Types, Keys & Constraints
Storage Purpose
audit_logs
id (UUID PK), actor_id (UUID FK NULLABLE), action (VARCHAR NOT NULL), target_type (VARCHAR), target_id (VARCHAR), details (JSONB), ip_address (VARCHAR), created_at (TIMESTAMPTZ INDEXED)
Immutable activity log for authentication, RBAC denials, and admin actions.


C5. API Design
All endpoints follow REST conventions under the API root (or /api/v1 prefix) and return structured JSON errors in the format {"detail": "<human-readable message>"}.
Method & Path (Table 23)
Auth & Required Role / Perm.
Request Body / Query
Success / Error Statuses
POST /auth/signup
Public (Visitor)
{email, username, full_name, password}
201 / 400, 409, 422
POST /auth/login
Public (Visitor)
{email, password}
200 / 401, 403, 429
POST /auth/refresh
Refresh Token
Refresh cookie or {refresh_token}
200 / 401, 403
POST /auth/logout
Bearer JWT (Any User)
Active session identifier
200 / 401
GET /auth/sessions & DELETE /auth/sessions/{id}
Bearer JWT (Own Session)
Path param session_id
200 / 401, 403, 404
GET /items & POST /items
Bearer JWT (User / can_create)
Query scope=all|mine; Body item fields
200, 201 / 401, 403, 422
PUT /items/{id} & DELETE /items/{id}
Bearer JWT (Owner / can_update / Admin)
Updated item fields
200 / 401, 403, 404
POST /groups & PATCH /groups/{id}/members/{uid}
Bearer JWT (User / Group Owner)
{can_create, can_update, can_assign}
200, 201 / 401, 403, 404
GET /admin/users, POST /admin/users/{id}/ban
Bearer JWT (admin only)
Query q, role, banned; Body {reason}
200 / 401, 403, 404
GET /admin/audit-logs & GET /admin/export.csv
Bearer JWT (admin only)
Query filters (action, actor, page)
200 / 401, 403

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 15 of 24
C6. JWT Authentication Design
                            |
JWT Claim / Property (Table 24)
Value & Security Rationale
sub (Subject)
Authenticated user's UUID; uniquely identifies the principal on every request.
role
User's role (user or admin) for fast claim inspection alongside live DB checks.
iat & exp
Issued-at timestamp and 15-minute expiration window; limits damage if an access token is intercepted.
Signing Algorithm & Secret
HS256 signed with JWT_SECRET loaded from environment variables (config.py).
Storage & XSS/CSRF Trade-offs
Access token is held in React memory/auth context (minimizing persistent XSS exposure) and paired with refresh rotation; if a 401 occurs, api.ts retries refresh once and logs out on failure.
Server Checks on Every Request
Verifies HS256 signature, verifies exp, queries PostgreSQL to ensure the user still exists, and confirms is_banned == false.

C7. RBAC Design
Every protected request passes through a deterministic authorization pipeline: (1) Extract and decode Bearer JWT → (2) Load fresh user record and reject if missing or is_banned → (3) Check system role (admin vs. user) → (4) Check record ownership (owner_id == user.id) → (5) Check group membership permissions (can_create, can_update, can_assign) → (6) Execute route handler.



Query-Level Ownership Enforcement: On list endpoints (GET /items), ownership and group visibility are enforced directly in the database query filter (owner_id = :uid OR group_id IN :accessible_groups) rather than fetching all rows and filtering in Python. Adding a new role or group permission only requires adding the constant/column in rbac.py and attaching the dependency to the target route.
C8. Admin Dashboard Design
Admin View (Table 25)
Endpoints Called
Filters & Pagination
Actions & Audit Events Written
Overview Statistics
GET /admin/stats
Real-time aggregate counts
Displays user, session, ban, and item metrics (read-only).
User Management
GET /admin/users, POST /admin/users/{id}/ban, PATCH /admin/users/{id}/role
Search query q, role, is_banned, page
Ban/Unban (writes USER_BANNED / USER_UNBANNED), Role Toggle (writes ROLE_CHANGED), Session Revoke (SESSION_REVOKED).
Content Moderation
GET /admin/items, POST /admin/items/bulk
Category, owner, group filter, pagination
Bulk delete/unassign; returns {affected, skipped} counts and logs BULK_ITEM_ACTION.
Activity & Security Log
GET /admin/audit-logs, GET /admin/security, GET /admin/export.csv
Action type, actor ID, date/page filters
Inspects failed logins by IP/account; CSV export applies identical active query filters and logs CSV_EXPORTED.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 17 of 24
C9. Security Design and Threats
Threat (Table 26)
Implemented Defence
File / Module
Password Database Leak
Adaptive bcrypt hashing combined with secret server-side PASSWORD_PEPPER.
backend/security.py, config.py
Stolen Access Token
Short 15-minute expiration (exp) plus live DB ban check on every request.
backend/security.py, rbac.py
Stolen Refresh Token
One-time refresh rotation; reusing an old refresh token triggers immediate revocation.
backend/security.py, database.py
Brute-Force Login
Per-account and per-IP failed attempt tracking with temporary HTTP 429 lockout.
backend/security.py, audit.py
Privilege Escalation & IDOR
Server-side Depends role/ownership/group checks; Pydantic schemas ignore client-supplied role or owner_id (prevents over-posting).
backend/rbac.py, main.py
XSS, CSRF & CORS Misuse
React automatic output escaping; strict ALLOWED_ORIGINS whitelist; SameSite/Bearer token separation.
backend/config.py, AuthContext.tsx
SQL Injection & Repo Secrets
Parameterized queries via Supabase/SQL client; .env excluded via .gitignore.
backend/database.py, .gitignore

C10. Deployment on Vercel
The frontend is deployed as a Vercel Vite project connected to the GitHub repository, building from frontend/ with output directory dist. The frontend discovers the backend API base URL via VITE_API_URL in frontend/src/api.ts, while the FastAPI service connects to Supabase PostgreSQL over TLS. Redeployments occur automatically on pushes to main or via the Vercel dashboard after updating environment variables.
Environment Variable (Table 27)
Service
Purpose (Values Omitted)
VITE_API_URL
Vercel Frontend
Base HTTPS URL of the deployed FastAPI backend service.
SUPABASE_URL / DATABASE_URL
Backend API
Connection endpoint and credentials for the hosted Supabase PostgreSQL instance.
SUPABASE_SERVICE_ROLE_KEY
Backend API
Server-side key used exclusively by FastAPI to perform authorized DB queries.
JWT_SECRET
Backend API
Cryptographic secret key used to sign and verify HS256 JWT tokens.
PASSWORD_PEPPER
Backend API
Application-wide secret mixed into passwords prior to bcrypt hashing.

CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 18 of 24
Environment Variable (Table 27)
Service
Purpose (Values Omitted)
ALLOWED_ORIGINS
Backend API
Comma-separated list of permitted CORS origins (localhost:5173, localhost:5174, and Vercel URL).


C11. Testing
Testing combines an automated pytest suite (using FastAPI's TestClient) against isolated test fixtures and manual end-to-end verification on the live Vercel deployment. Run automated tests from backend/ via pytest -v.
Test Case Name (Table 28)
Requirement Checked
Result
test_signup_and_login_pepper_verification
FR-AUTH-01, FR-AUTH-02, FR-AUTH-03
PASS
test_expired_and_tampered_jwt_returns_401
FR-AUTH-03, AC-01, AC-02
PASS
test_refresh_rotation_and_replay_detection
FR-AUTH-04, FR-AUTH-05
PASS
test_brute_force_lockout_threshold
FR-AUTH-08
PASS
test_cross_user_ownership_isolation_403
FR-RBAC-03, AC-03
PASS
test_group_permission_matrix_create_update_assign
FR-RBAC-04, FR-RBAC-05, AC-04
PASS
test_banned_user_rejected_on_next_request
FR-RBAC-08, AC-05
PASS
test_admin_cannot_ban_admin_or_demote_self
FR-RBAC-07, AC-06
PASS
test_admin_bulk_action_and_filtered_csv_export
FR-ADM-06, FR-ADM-07
PASS






Part D. Evidence: Screenshots of the Running Application
Take every screenshot on the deployed Vercel URL, with the address bar visible and the logged-in user shown. Crop to the relevant area. Give each a number, a caption saying what it proves and the requirement ID. Mask passwords and tokens.
Part E. Project Management and Conclusion
Prerequisites: Python 3.11+, Node.js 18+, Git, and a Supabase PostgreSQL project.
Configure Environment Variables: Create backend/.env (never committed to Git) with example keys: SUPABASE_URL=https://wepdztukgubvbtaxbwmx.supabase.co
SUPABASE_SERVICE_ROLE_KEY=sb_publishable_NhDGoAAl9oPdyKitr5p13A_pXKISmRn
JWT_SECRET=sbb_local_jwt_secret_key_948271650392847162534
PASSWORD_PEPPER=sbb_local_password_pepper_83746519283746519283
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=7
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173,http://localhost:5174,http://127.0.0.1:5174,https://sugar-bloom-bakery-five.vercel.app
COOKIE_SECURE=false



Start the Backend: Navigate to backend/, install dependencies (pip install -r requirements.txt), optionally seed demo users (python seed.py), and start Uvicorn: uvicorn main:app --reload --port 8000.
Start the Frontend: Navigate to frontend/, install packages (npm install), and start Vite: npm run dev (opens at http://localhost:5173 or 5174).
Run Automated Tests: From backend/, run pytest -v to verify JWT expiry, refresh rotation, ownership isolation, group permissions, and admin rules.
Log In with Demo Accounts: Open the app and log in as either an admin or standard user role using the demo credentials listed exclusively in the Appendix of this PDF report (never stored in repository Markdown files).

E2. GitHub Work
Development followed a feature-branch workflow on feature/product-management in nusrat10-cell/sugar-bloom-bakery, separating backend security/RBAC modules, frontend authentication/UI integration, and documentation commits.
Branch / Feature Area (Table 29)
Key Files & Commits
What It Delivered
Initial Frontend & Project Setup
frontend/, .gitignore, docs/
Initialized React + TypeScript Vite scaffold, user stories, and project structure.
Backend Security & JWT Auth
backend/security.py, config.py, database.py
Implemented peppered bcrypt password hashing, JWT creation/verification, and session handling.
RBAC, Ownership & Audit Logging
backend/rbac.py, audit.py, seed.py
Built centralized FastAPI role/owner/group dependencies, audit trails, and demo account seeding.
Frontend Auth, CRUD & Bakery Theme
frontend/src/AuthContext.tsx, api.ts, App.tsx, index.css
Integrated token refresh, item filtering, Admin ban/role/CSV controls, and custom bakery UI styling.

E3. Limitations
Cold-Start Latency on Free-Tier Hosting: When the backend service idles on free cloud infrastructure, the first login or signup request can experience a 20–40 second cold-start delay.
In-Memory Rate-Limit Counter: Brute-force login attempt counters reset if the backend worker restarts, whereas persistent Redis-backed counters would survive restarts.
No Email Verification on Signup: New accounts become active immediately upon registration without sending an email confirmation link.
CSE309 Final Project Submission Report — Sugar Bloom BakeryPage 22 of 24
E4. Future Work
Persistent Distributed Rate Limiting: Move login lockout counters into Redis or a dedicated PostgreSQL rate-limit table so lockouts persist across server restarts.
Low-Stock Automated Alerts: Add configurable stock thresholds on bakery items that notify group owners when daily pastry inventory drops below minimum levels.
Password Reset via One-Time Email Tokens: Implement self-service forgot-password recovery using single-use, time-bounded reset tokens.
E5. Sources, Libraries and Tools
Name (Table 30)
Version / Reference
Purpose & Attribution
FastAPI & Pydantic
https://fastapi.tiangolo.com
REST API routing, request validation, and dependency injection for RBAC.
React, TypeScript & Vite
https://react.dev • https://vitejs.dev
Component-based frontend UI, type safety, and production build bundling.
Supabase (PostgreSQL)
https://supabase.com
Hosted PostgreSQL database for users, sessions, groups, bakery items, and audit logs.
PyJWT & bcrypt
RFC 7519 • PyPI
HS256 JWT token signing/verification and peppered password hashing.
AI Assistant (Gemini)
Code Review & CSS/Report Drafting
Used for debugging CORS/hash mismatches, refining index.css bakery styling, and structuring documentation; all backend logic, database queries, and security rules were verified and tested directly by the author.

