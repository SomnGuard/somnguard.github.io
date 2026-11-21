# SomnGuard

SomnGuard is a static, browser-only demonstration of a driver-alertness monitoring portal and its administration console. The public page presents the product and demo authentication flows. The admin page presents sample security, device, telemetry, monitoring, analytics, audit, and configuration screens.

All repository documentation and source comments are written in English. The visible interface is currently in Spanish; its text is product content, not developer documentation.

## Project boundaries

- The site is plain HTML, CSS, and JavaScript. It has no package manifest, build step, framework runtime, or server-side application in this repository.
- `js/seed.js` supplies fixed sample records to the admin screens. It is not a database client and does not fetch live data.
- The public login accepts only the demo credentials `admin@somnguard.com` and `1234`. Its session is a small JSON object stored in browser `localStorage` under `somnguard_user`.
- Registration and password recovery validate and display simulated success messages. They do not create accounts or send email.
- Admin controls are a UI prototype. The role switcher changes the locally simulated feature matrix; it is not authentication or server-side authorization. Most create, update, delete, retry, report, and non-CSV export controls show simulated results. CSV export, clipboard copy, and the sample Web Audio sound work in the browser.
- Treat all sample users, device identifiers, tokens, audit entries, IP addresses, metrics, and timestamps as demo content. Do not use the front-end checks or demo secrets as production security controls.

## Start the site

Open `index.html` directly, or serve this directory with any static web server. No dependency installation is required. The admin console is at `admin.html`; successful demo login also navigates there. The admin router uses the URL hash, for example `admin.html#/admin/devices`.

## Repository map

| Path | Responsibility |
| --- | --- |
| `index.html` | Spanish public landing page, demo login/register/recovery modals, inline dashboard markup, and public footer. |
| `admin.html` | Admin shell: top bar, role switcher, notification and account menus, grouped navigation, render targets, and script loading order. |
| `css/styles.css` | Public page theme, hero, authentication modal, form states, inline dashboard, charts, toast messages, footer, and responsive rules. |
| `css/admin.css` | Admin design tokens and styles for the shell, navigation, controls, tables, forms, dialogs, charts, dashboard, and responsive layouts. |
| `js/app.js` | Public-page interactions: toast, logo animation, input sanitizing, validation, modals, demo authentication, local session, canvas charts, and download placeholder. |
| `js/seed.js` | Static admin fixture data and the admin/user feature matrix, exposed as `SG_SEED`. |
| `js/admin-core.js` | Shared admin state and helpers, hash router, feature guards, menus, shell interactions, and boot sequence; exposes `window.SG`. |
| `js/views-dashboard.js` | Admin overview cards, charts, and recent activity. |
| `js/views-security.js` | Users, user details, roles, permissions, sessions, password resets, email verification, and login audit. |
| `js/views-catalog.js` | Event catalogues, sound patterns, event types, statuses, and state transitions. |
| `js/views-devices.js` | Device list/details, assignments, device configurations, provisioning tokens, and provisioning audit. |
| `js/views-telemetry.js` | Event list/details, evidence, and alerts. |
| `js/views-ops.js` | Notifications, analytics, reports, global audit, observability, and settings. |

### Admin script order

The order in `admin.html` is required. `seed.js` must define `SG_SEED` before the core initializes; `admin-core.js` creates `SG` and the shared view registry; each `views-*.js` file then registers its page functions in `SG_VIEWS`. The core waits for `DOMContentLoaded` before the first render, so all view scripts must be loaded before that event.

## Public-page behavior

1. `index.html` renders the landing hero, static logo, login and registration entry points, and footer.
2. The login form sanitizes the email, validates both fields, and checks the hard-coded demo pair. On success it stores `{ name, email }` in local storage and redirects to `admin.html`.
3. Registration validates the name, email, phone, password strength, and confirmation, then shows a success message. The form is not sent to a service and the account is not stored.
4. Password recovery validates the email and displays a generic simulated confirmation. No email is sent.
5. `app.js` restores a stored session to update the public header. Logging out clears the stored session and resets forms.

The markup for a small inline dashboard is present in `index.html`, but the current successful-login flow redirects to the admin console; it does not reveal that inline dashboard.

## Admin navigation and route map

The admin console is a single-page interface driven by hash routes. `SG.parseHash()` removes the hash prefix and query string, `SG.matchRoute()` finds the required feature, and `SG.dispatch()` calls the page renderer from `SG_VIEWS`. The sidebar active state, feature guard, breadcrumb, footer, and scroll position are updated on every render.

| Hash path | View | Required feature |
| --- | --- | --- |
| `#/admin/dashboard` | Dashboard | `analytics.read` |
| `#/admin/users` and `#/admin/users/:id` | User list and user detail | `user.read` |
| `#/admin/roles` | Roles | `role.read` |
| `#/admin/permissions` | Role/feature matrix | `role.read` |
| `#/admin/sessions` | Sessions | `user.read` |
| `#/admin/password-resets` | Password reset records | `user.read` |
| `#/admin/email-verifications` | Email verification records | `user.read` |
| `#/admin/login-audit` | Login audit | `audit.read` |
| `#/admin/catalog/event-categories` | Event categories | `catalog.read` |
| `#/admin/catalog/severities` | Severity levels | `catalog.read` |
| `#/admin/catalog/media-types` | Evidence media types | `catalog.read` |
| `#/admin/catalog/sound-patterns` | Alert sound patterns | `catalog.read` |
| `#/admin/catalog/event-types` and `#/admin/catalog/event-types/:code` | Event types and detail | `catalog.read` |
| `#/admin/catalog/statuses` | Status definitions | `catalog.read` |
| `#/admin/catalog/transitions` | Allowed status transitions | `catalog.read` |
| `#/admin/devices` and `#/admin/devices/:id` | Device list and detail | `device.read` |
| `#/admin/assignments` | Device-to-user assignments | `device.read` |
| `#/admin/device-configs` | Device configurations and history | `device.config` |
| `#/admin/provisioning-tokens` | Provisioning tokens | `device.provision` |
| `#/admin/provisioning-audit` | Provisioning audit | `audit.read` |
| `#/admin/events` and `#/admin/events/:id` | Telemetry event list and detail | `event.read` |
| `#/admin/evidence` | Event evidence metadata | `event.read` |
| `#/admin/alerts` | Alert records | `alert.read` |
| `#/admin/notifications` | Notification queue and templates | `notification.read` |
| `#/admin/analytics-timeline` | Event timeline | `analytics.read` |
| `#/admin/analytics-metrics` | Daily analytics | `analytics.read` |
| `#/admin/reports` | Report list and report actions | `analytics.report` |
| `#/admin/audit` | Cross-entity audit tabs | `audit.read` |
| `#/admin/observability` | Health and observability mockup | `audit.read` |
| `#/admin/settings` | Read-only settings proposal | `catalog.read` |

Unknown routes render a 404 page. The router also renders example 403, 429, and 500 response pages for `#/403`, `#/429`, and `#/500`.

### View renderer registry

Each view module adds functions to `window.SG_VIEWS`; links and buttons call selected actions from `window.SGV`.

| Module | Registered page renderers | Representative action helpers |
| --- | --- | --- |
| `views-dashboard.js` | `dashboard` | — |
| `views-security.js` | `users`, `userDetail`, `roles`, `permissions`, `sessions`, `resets`, `verifications`, `loginAudit` | User selection/create/suspend/delete, role creation, login audit payload. |
| `views-catalog.js` | `catSimple`, `sounds`, `eventTypes`, `eventTypeDetail`, `statuses`, `transitions` | `playSound`, `transNew`, `catNew`. |
| `views-devices.js` | `devices`, `deviceDetail`, `assignments`, `configs`, `tokens`, `provAudit` | Device create/key rotation/config edit/status change and token create. |
| `views-telemetry.js` | `events`, `eventDetail`, `evidence`, `alerts` | `evViewer` opens the evidence metadata preview. |
| `views-ops.js` | `notifications`, `timeline`, `metrics`, `reports`, `audit`, `observability`, `settings` | Notification details/send, AI summary, report creation. |

### Roles and feature checks

`js/seed.js` defines six modules and nineteen feature codes. The demo `admin` role receives all nineteen. The demo `user` role receives `user.read`, `device.read`, `device.claim`, `event.read`, `notification.read`, and `analytics.read`. `admin-core.js` checks a route's feature against the currently selected role and renders a 403-style explanation when access is missing. This is a demonstration of navigation gating only; it does not protect data or operations.

The feature vocabulary is grouped as follows: `security` has `user.read`, `user.write`, `role.read`, `role.write`, and `audit.read`; `device_management` has `device.read`, `device.write`, `device.config`, `device.provision`, and `device.claim`; `telemetry` has `event.read`, `event.write`, and `alert.read`; `monitoring` has `notification.read` and `notification.write`; `analytics` has `analytics.read` and `analytics.report`; `parameterization` has `catalog.read` and `catalog.write`.

The admin shell also supports a collapsible desktop sidebar, expandable module groups, a mobile navigation drawer, a light/dark body class, notification and account dropdowns, modal/drawer dismissal with Escape, and a simulated refresh timestamp. Global search opens with Ctrl+K or Cmd+K, searches sample user names/emails, device serials/claim codes, event IDs/types, and provisioning-token IDs, and shows at most twelve matches.

## Sample data reference

`SG_SEED` is assembled inside an immediately invoked function in `js/seed.js`. Its arrays are static fixtures used directly by the view renderers. The dataset is grouped as follows:

| Collection | Contents |
| --- | --- |
| `MODULES`, `FEATURES`, `ALL_19`, `USER_6`, `MATRIX`, `ROLES` | Authorization vocabulary, feature codes, role summaries, and the role-to-feature demo matrix. |
| `USERS`, `USER_ROLES` | Eight sample accounts, their profile/status/login fields, and role assignments. |
| `SESSIONS`, `PASSWORD_RESETS`, `EMAIL_VERIFICATIONS`, `AUDIT_LOGIN` | Session lifecycle examples, reset/verification records, and successful or failed login attempts. |
| `CATEGORIES`, `SEVERITIES`, `MEDIA_TYPES`, `SOUNDS`, `EVENT_TYPES` | Event taxonomy, severity priority, image/video limits, nine alert sounds, and eighteen event definitions with thresholds and versions. |
| `STATUS_CATEGORIES`, `STATUSES`, `TRANSITIONS` | Status groupings, status codes, and allowed transitions used by catalogue screens. |
| `DEVICES`, `ASSIGNMENTS`, `DEVICE_CONFIGS`, `CONFIG_HISTORY` | Device identifiers and health timestamps, current/historical ownership, configuration snapshots, and change history. |
| `PROV_TOKENS`, `PROV_AUDIT` | Provisioning token use/expiry/revocation examples and their audit events. |
| `EVENTS`, `EVIDENCES`, `ALERTS` | Detected events, metadata, evidence object references, and related alert records. |
| `NOTIFICATIONS`, `NOTIF_TEMPLATES` | Notification delivery lifecycle examples and proposed event/severity templates. |
| `METRICS_DAILY`, `REPORTS` | Seven daily aggregate rows and sample generated/in-progress reports. |
| `STATUS_AUDIT` | Cross-entity status changes, actor, timestamp, and reason. |
| `LAST_MV_REFRESH` | Initial sample refresh timestamp for analytics footer/status copy. |

Fields use database/API-style names such as `created_at`, `is_active`, `status`, `serial`, `severity`, and `occurred_at` so the UI can resemble an operational console. Relationships are stored as identifiers or email/serial strings rather than enforced foreign keys. Values and timestamps are illustrative; some actions display proposed API/database behavior that is not implemented here.

## Shared JavaScript interfaces

### Public page (`js/app.js`)

| Area | Main functions and responsibility |
| --- | --- |
| Feedback and password display | `showToast()` creates and removes transient messages; `togglePassword()` changes a password field between hidden and visible. |
| Brand animation | `soloLogoAnimation()` locates the hero SVG, animates pupil, eyelid, and mouth attributes, picks weighted behaviors, and stops on page unload. |
| Input rules | `sanitize*()` normalize or limit user-entered values; `isValid*()` and `validate*()` return validation outcomes; `getPasswordStrength()` estimates a display level. |
| Field and modal state | `setFieldError()` / `clearFieldError()` update inline messages and classes; modal helpers open, close, switch, focus, and dismiss auth dialogs. |
| Live feedback | Input listeners sanitize values, mark fields as touched on blur, update the password meter, and validate touched fields. |
| Session and forms | `saveSession()`, `getSession()`, and `clearSession()` manage the local demo session; `handleLogin()`, `handleRegister()`, and `handleForgotPassword()` implement the offline form flows. |
| Dashboard charts | `drawLineChart()` and `drawBarChart()` paint sample values into responsive canvases; `renderDashboardStats()` refreshes the displayed totals and history. |
| Download placeholder | `downloadApp()` presents the current download/demo response; no mobile application binary is included in this repository. |

Auth form validation limits are encoded in `app.js`: names are 3–30 letters/spaces, email is at most 50 characters, phone is 7–30 digits with optional leading `+`, and registration passwords require 8–72 characters with upper/lowercase letters, a number, a symbol, and no spaces. The registration hint in the HTML says 8–20 characters, while the input sanitizer currently allows up to 72; the code is the effective limit. The name sanitizer preserves hyphens and apostrophes, but final name validation accepts only letters and spaces. Login uses the looser demo password minimum of four characters before comparing the hard-coded credential.

The password-strength meter is informational: it scores length at 8 and 12 characters, mixed letter case, a digit, and a symbol. Scores map to weak (0–2), fair (3), good (4), or strong (5); form submission still uses the separate password rule above.

### Admin core (`js/admin-core.js`)

`window.SG` is the shared API consumed by page modules and inline admin controls. It exposes:

- `state`, `can()`, and `feats()` for current UI state and role feature lookup.
- `esc()`, date/time formatters, `ago()`, and `trunc()` for safe text insertion and display formatting.
- `toast()`, modal/drawer helpers, `confirmModal()`, `exportCSV()`, `copyTxt()`, and `errEnvelope()` for shared interactions.
- Badge/chip and page helpers (`deviceBadge()`, `evBadge()`, `userBadge()`, `cfgBadge()`, `notBadge()`, `sevBadge()`, `outcomeBadge()`, `catChip()`, `strip()`, `page()`, `guardBlock()`, and `emptyState()`).
- Search, navigation, theme, user, notification, role, refresh, render, and route helpers used by `admin.html` and the view modules.

`window.SG_VIEWS` is the renderer registry. `window.SGV` is a small shared namespace for view-specific actions such as opening detail drawers or demo modals. The core's `state` keeps page filters, pagination/selection, active tabs, detail identifiers, role, and the last simulated refresh time between rerenders.

## Styling reference

`css/styles.css` contains the public-page design tokens and styles in this order: reset/theme, header, hero, authentication modal and form states, password visibility/strength, registration and OTP layouts, inline dashboard and charts, toasts, inline success/demo hints, responsive breakpoints at 1200, 1024, 968, 768, 640, 480, and 360 pixels, verification-page styling, and footer. It also reduces motion when the operating-system preference requests it and has a short-landscape layout rule.

`css/admin.css` contains the admin tokens and component styles: shell/top bar, sidebar states, buttons, cards and page headers, form controls and filters, tables and pagination, badges/tabs/timelines, modal and drawer surfaces, analytics components, admin dashboard visuals, and later refinement overrides. Media queries adapt the interface at 1180 and 767 pixels. CSS class names are shared contracts with the HTML and strings generated by the JavaScript views; changing a class requires checking both the markup and the relevant stylesheet.

## Maintenance notes

- Keep `admin.html` script tags in dependency order when adding or moving a view module.
- When adding an admin route, update the route list and dispatch logic in `js/admin-core.js`, navigation markup in `admin.html`, the feature matrix/catalogue if needed, and the matching view module.
- Keep generated HTML text escaped when it can contain fixture or user-provided values. `SG.esc()` is the shared HTML-text escaping helper.
- The code intentionally keeps user-facing Spanish labels. Update documentation and source comments in English while preserving the UI language unless a product-language change is requested.
- There is no test runner or build configuration in this repository. Review changes in a browser when visual or interactive behavior needs checking.
