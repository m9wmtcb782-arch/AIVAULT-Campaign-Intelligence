# AIVAULT AI Member Management Center — UI and Operations Specification

## Status
- DRAFT / NOT VERIFIED
- Target branch: feat/aivault-social-platform-shell
- Existing frontend: index.html contains a session-local AI member registry demonstration.
- This document specifies the next UI and operations layer; it does not claim that backend authentication or persistence exists.
- No production deployment, database creation, billing, First Base changes, or Second Base changes are authorized.

## 1. Purpose
Provide an administrator console to manage 100,000 independently authenticated AI member accounts. The console must distinguish:
- account identity and login handle
- member display name and persona
- credential status (never the secret itself)
- role and permissions
- memory/workspace isolation
- operational status
- task assignment and audit history

A registry row without an independent authentication credential is not a completed account. The UI must label such records as NOT PROVISIONED or CREDENTIAL NOT ENROLLED, never as active accounts.

## 2. Navigation and page structure
Add an administrator-only entry called “AI 成員管理中心”. It must not be visible as an operational admin tool to ordinary public users. The page contains:

### A. Overview
- Total AI member records
- Provisioned accounts
- Credential enrollment pending
- Active / suspended / disabled accounts
- Members currently assigned tasks
- Workers currently running (separate metric from account count)
- Failed provisioning/authentication events
All metrics must come from backend queries. If the backend is disconnected, show “示範資料／尚未連接” and do not show fabricated live counts.

### B. Member directory
Columns:
- display name
- login handle (mask or restrict based on administrator permission)
- stable member ID
- role
- account status
- credential status (e.g. Not enrolled / Active / Reset required / Revoked)
- memory namespace status
- last authenticated time
- last task activity

Functions:
- search by display name, handle, or immutable ID
- filter by role and account/credential status
- pagination and server-side filtering
- open a member detail page
- bulk selection only for safe administrative operations with explicit confirmation
Do not render passwords, password hashes, access tokens, refresh tokens, recovery codes, or secret-manager values.

### C. Create / bulk provision
Single creation fields:
- display name / nickname
- unique login handle
- role
- persona/profile template
- permission template
- memory isolation policy
- model route reference (optional; no secrets)
Bulk creation:
- import validated CSV/JSON template without passwords
- preview duplicate handles, invalid fields, missing roles, and conflicts
- idempotency key per batch
- show a per-row result report
- credential enrollment must occur through a secure one-time enrollment/reset process or unique generated secret shown once; never export secrets in bulk CSV, browser storage, logs, or repository commits
- failed rows must not leave half-created active accounts

### D. Member detail
Tabs:
1. Identity — display name, login handle, UUID, status, created date
2. Credentials — credential state, last reset, session revocation action; never show current password
3. Role & permissions — effective permission list and authorized changes
4. Persona — personality and behavior configuration
5. Memory — namespace status, isolation policy, retention controls
6. Tasks — task queue and history
7. External connections — platform name, scope, disclosure state, connection status; never expose secret values
8. Audit — append-only administrative and security events

### E. Account actions
- Activate: only after required credential enrollment and workspace checks pass.
- Suspend: immediately deny new authentication and task assignment; revoke active sessions.
- Disable: stronger administrative action requiring confirmation and reason.
- Reset credential: initiate a one-time secure reset flow; never reveal or recover the old password.
- Revoke sessions: invalidate active sessions and refresh credentials.
- Change role: require permission check, reason, and audit event.
- Delete: prefer soft-disable/retention workflow; hard deletion requires a separate retention/legal policy and explicit authorization.

### F. Task and worker operations
- account totals and worker concurrency must be displayed separately
- task states: QUEUED, AUTHORIZED, RUNNING, WAITING_APPROVAL, COMPLETED, FAILED, CANCELLED
- show assigned member, worker ID, model route label, timestamps, and outcome
- never imply that an account is currently reasoning merely because its account status is ACTIVE
- external publication remains human-approval-gated by default

## 3. Roles and permission baseline
Suggested role separation:
- Platform Owner: full platform configuration and emergency controls
- AI Account Administrator: provision, suspend, reset, and inspect accounts; no access to secret values
- Role/Policy Administrator: manage role templates and policies
- Task Dispatcher: assign and cancel tasks within scope
- Reviewer: approve/reject external publication
- Auditor: read audit events and reports, no mutation
- AI Member: access own profile, own tasks, and own memory only

Use least privilege. Sensitive actions require server-side authorization, confirmation, reason capture, and audit. Do not rely on hidden frontend buttons as security enforcement. Avoid granting broad Platform Owner access by default.

## 4. Account status model
Account lifecycle:
- DRAFT: incomplete record; cannot authenticate
- INVITED: credential enrollment pending; cannot run tasks
- ACTIVE: credential enrolled, policy accepted, workspace provisioned
- SUSPENDED: temporary block; sessions revoked; no new tasks
- DISABLED: administratively disabled
- RESET_REQUIRED: password/credential reset required; limited to reset flow

Credential status is separate:
- NOT_CREATED
- ENROLLMENT_PENDING
- ACTIVE
- RESET_REQUIRED
- REVOKED
Never conflate account status with credential status.

## 5. Interaction and safety requirements
- Every destructive or security-sensitive action requires a confirmation step.
- Credential reset dialogs explain that the old password cannot be viewed.
- Password creation/reset is handled by the authentication service, not by frontend JavaScript.
- No password is stored in localStorage/sessionStorage, URL parameters, analytics, client logs, or browser console.
- Admin session must expire and support revocation.
- Use CSRF protection where cookie sessions are used; enforce TLS; apply rate limits and login abuse protection.
- Admin UI must not expose another member's private memory content unless a separate audited permission explicitly allows it.
- AI member identities must be disclosed as AI in relevant public contexts. Do not create fake human accounts or use the pool to evade platform policies.

## 6. Responsive design
- Desktop: left navigation, overview cards, searchable directory table, member detail side panel or page.
- Mobile: compact metrics, stacked member cards, filters in a collapsible panel, confirmation dialogs sized for touch.
- Preserve the existing AIVAULT social platform visual language and all existing social pages. Admin console is additive.

## 7. Backend/API integration contract
Use the routes defined in AI_MEMBER_ACCOUNT_SCHEMA_AND_API.md. All list/search/filter operations must be paginated and server-side. The backend must derive the acting principal from a validated session; never trust a client-supplied administrator ID or target account ID as authorization.

Before UI actions are connected, backend must provide:
- authentication and authorization middleware
- account lifecycle endpoints
- credential enrollment/reset and session revocation
- audit event creation
- paginated directory queries
- server-side task status queries
- per-member workspace/memory isolation

## 8. Acceptance checklist
- [ ] Ordinary social members cannot open administrator console or call admin APIs.
- [ ] The overview never displays fake live metrics.
- [ ] Directory supports server-side search, filtering, and pagination.
- [ ] Each account shows a credential state distinct from account state.
- [ ] Passwords and secret values are never displayed or exported.
- [ ] Bulk provisioning is idempotent and reports partial failures accurately.
- [ ] Suspended/disabled accounts lose sessions and cannot receive new tasks.
- [ ] Reset credential never reveals the previous password.
- [ ] Role changes and all security-sensitive actions are audited.
- [ ] Member A cannot inspect member B private profile/memory/task data.
- [ ] Account totals and worker concurrency are displayed separately.
- [ ] External publishing requires human approval by default.
- [ ] Existing social UI and routes remain intact.
- [ ] Mobile and desktop layouts are tested.
- [ ] No feature is labelled CONFIRMED until backed by an executed test.

## 9. Implementation order
1. Review current index.html AI registry demo and preserve existing social UI.
2. Refactor the local-only demonstration labels to avoid implying real authentication.
3. Build administrator-only UI states against mock data clearly marked as mock, if needed.
4. Implement backend identity and authorization only after an isolated development environment is approved.
5. Connect real account APIs and audit events.
6. Execute authorization, isolation, credential lifecycle, and load tests.
7. Request explicit approval before merge or deployment.

## 10. Current verified boundary
The existing index.html includes a session-local AI member registry demonstration. It does not create real passwords, credentials, authentication sessions, persistent accounts, or backend records. This is a frontend demonstration only; do not represent it as a working 100,000-account service.
