# Market Minder Frontend — Knowledge Transfer Document

> **Document Type:** Engineering Handover / Knowledge Transfer (KT)
> **Project:** Market Minder — Email Automation Web Application
> **Stack:** React 19 + Vite + TypeScript + Redux Toolkit
> **Prepared for:** Incoming Developer / Maintainer
> **Last Updated:** May 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Tech Stack](#2-tech-stack)
3. [Repository Structure](#3-repository-structure)
4. [Frontend Architecture](#4-frontend-architecture)
5. [Folder Structure Breakdown](#5-folder-structure-breakdown)
6. [Routing System](#6-routing-system)
7. [Authentication & Authorization](#7-authentication--authorization)
8. [API Layer Documentation](#8-api-layer-documentation)
9. [State Management](#9-state-management)
10. [Reusable Components](#10-reusable-components)
11. [Major Business Features](#11-major-business-features)
12. [Forms & Validation](#12-forms--validation)
13. [UI & Styling System](#13-ui--styling-system)
14. [Performance Optimizations](#14-performance-optimizations)
15. [Environment Configuration](#15-environment-configuration)
16. [Build & Run Instructions](#16-build--run-instructions)
17. [Deployment Flow](#17-deployment-flow)
18. [Error Handling & Logging](#18-error-handling--logging)
19. [Coding Standards & Best Practices](#19-coding-standards--best-practices)
20. [Known Issues / Technical Debt](#20-known-issues--technical-debt)
21. [Important Developer Notes](#21-important-developer-notes)
22. [Suggested Improvements](#22-suggested-improvements)
23. [Appendix](#23-appendix)

---

## 1. Project Overview

### Purpose

Market Minder is an internal email automation platform built for B2B and B2C outreach workflows. It enables internal marketing teams to build, manage, and launch email campaigns with AI-assisted email generation, audience management, and tracking analytics.

### Business Use Case

Internal teams use Market Minder to:

- Create and manage outbound email campaigns targeting industry-specific contact lists
- Build and manage reusable email templates (with a visual block-based builder)
- Segment audiences into groups and normalize contact data before sending
- Generate personalized AI-powered email drafts and follow-up sequences
- Track open rates, click-through rates, and campaign cost/performance on a dashboard
- Administer users, departments, and role-based permissions

### High-Level Workflow

```
User logs in → Permission-gated sidebar navigation → 
  Campaign List → Create/Edit Campaign → 
    Run Campaign Wizard (6-step flow):
      Step 1: Campaign Details
      Step 2: Audience Preview (contact selection from groups)
      Step 3: Selected Audience Preview (normalized contacts)
      Step 4: Email Draft (AI generation + template selection)
      Step 5: Follow-Up Setup
      Step 6: Launch (Send Now / Schedule)
```

### Key User Types

| Role        | Access Level                                                              |
|-------------|---------------------------------------------------------------------------|
| `superadmin`| Full system access, user management, all modules                          |
| `admin`     | Manages campaigns, audiences, templates, settings, users                  |
| `manager`   | Campaigns, audiences, templates; limited user access                      |
| `user`      | Read/run campaigns; access controlled by granular JWT permissions          |

> **Note:** Roles are hierarchical. Role level is enforced both in the route guard (`ProtectedRoute`) and via JWT-embedded per-resource CRUD flags parsed by `Functions.hasPermission()`.

### Core Modules

- **Dashboard** — Campaign KPIs, cost metrics, event trends
- **Campaigns** — List, create, delete campaigns
- **Run Campaign** — 6-step wizard: audience → email draft → follow-up → launch
- **Audiences** — Contact group management
- **Templates** — Visual block-based email template builder
- **Users & Roles** — User CRUD, role/permission editor, departments
- **Analytics** — Operational analytics and email event reports
- **Integrations** — OAuth-based third-party integration flow (e.g., email provider)
- **Settings** — Account info, password change

---

## 2. Tech Stack

| Category              | Library / Tool                       | Version     | Notes                                                    |
|-----------------------|--------------------------------------|-------------|----------------------------------------------------------|
| **UI Framework**      | React                                | ^19.1.1     | With concurrent features; uses `createRoot`               |
| **Language**          | TypeScript                           | via Vite    | Strict mode via `tsconfig.app.json`                      |
| **Build Tool**        | Vite                                 | ^5.x        | Path alias `@/` → `src/`                                 |
| **State Management**  | Redux Toolkit (RTK)                  | ^2.9.0      | Slices + thunks; no persist middleware                   |
| **Server State**      | TanStack React Query                 | ^5.56.2     | Used selectively alongside RTK                           |
| **Routing**           | React Router DOM                     | ^6.26.2     | BrowserRouter; lazy-loaded pages; permission-based guards|
| **HTTP Client**       | Axios                                | ^1.11.0     | Custom instance with request/response interceptors        |
| **UI Components**     | shadcn/ui (Radix UI primitives)      | Various     | Primary component library; customized via Tailwind        |
| **UI Components**     | MUI (Material UI)                    | ^7.3.2      | Used alongside shadcn for some data-heavy components      |
| **Styling**           | Tailwind CSS                         | via config  | CSS variable-based theming; dark mode class support       |
| **Icons**             | Lucide React + MUI Icons             | Various     | Dual icon system                                         |
| **Form Handling**     | React Hook Form                      | ^7.53.0     | With `@hookform/resolvers`                               |
| **Validation**        | Zod                                  | ^3.23.8     | Schema-based form validation                             |
| **Rich Text Editor**  | Tiptap                               | ^3.3.0      | Used in template builder and email editor                |
| **Drag & Drop**       | @dnd-kit                             | ^6.3.1      | Used in template block builder                           |
| **Charts**            | Recharts + react-apexcharts          | Various     | Dual charting; Recharts for trends, ApexCharts for KPIs  |
| **Date Handling**     | date-fns                             | ^3.6.0      | Utility-based; no moment.js                              |
| **Maps**              | Mapbox GL                            | ^3.13.0     | Imported as dependency; integration status unclear        |
| **Notifications**     | Sonner + shadcn Toaster              | ^1.5.0      | Dual toast system                                        |
| **Cryptography**      | crypto-js                            | ^4.2.0      | AES encrypt/decrypt for local storage data               |
| **HTML Sanitization** | DOMPurify                            | ^3.4.1      | Used when rendering user-generated HTML email content    |
| **Testing**           | Vitest + React Testing Library       | ^3.x / ^16  | Full test suite with `jsdom`; coverage via `@vitest/coverage-v8` |
| **Linting**           | ESLint 9 (flat config)               | ^9.9.0      | React hooks plugin + react-refresh plugin                |
| **Containerization**  | Docker + Nginx                       | nginx 1.25  | Static file serving via nginx                            |

---

## 3. Repository Structure

This is a **frontend-only monorepo** — there is no backend code in this repository. All API communication happens over HTTP to a separate backend service configured via environment variables.

```
market-minder-frontend/
├── src/                        # Application source code
│   ├── api/                    # Axios instance and API endpoint definitions
│   ├── app/                    # Redux provider, hooks, middleware
│   ├── assets/                 # Static assets (SVGs, images)
│   ├── common/                 # Truly generic, non-business UI primitives
│   ├── components/             # Feature-specific React components
│   ├── config/                 # Auth config and user config utilities
│   ├── contexts/               # React context definitions (legacy/test stubs)
│   ├── features/               # Redux slices, thunks, and API functions per feature
│   ├── hooks/                  # Custom React hooks
│   ├── lib/                    # Pure utilities, API helpers, permission logic
│   ├── pages/                  # Top-level routed page components
│   ├── routes/                 # Route guard components
│   ├── server/                 # Placeholder server API stub (not production-used)
│   ├── store/                  # Redux store configuration
│   ├── types/                  # TypeScript type definitions
│   ├── App.tsx                 # Root component with all route definitions
│   └── main.tsx                # React DOM entry point
├── __tests__/                  # Mirror of src/ for test files
├── __mocks__/                  # Vitest mock data files
├── docs/                       # Project documentation (this file)
├── public/                     # Static public assets
├── coverage/                   # Generated test coverage reports
├── Dockerfile                  # Production Docker build
├── nginx.conf                  # Nginx config for serving the SPA
├── vite.config.ts              # Vite configuration
├── vitest.config.ts            # Vitest test configuration
├── tailwind.config.ts          # Tailwind CSS theme
├── tsconfig.json               # TypeScript root config
├── tsconfig.app.json           # TypeScript app-specific config
├── components.json             # shadcn/ui component registry config
└── package.json                # Dependencies and scripts
```

---

## 4. Frontend Architecture

### Component Architecture

The project follows a **feature-collocated** component pattern:

```
Feature boundary:
  src/features/<feature>/       ← Redux slice + thunks + API calls
  src/components/<feature>/     ← React components specific to that feature
  src/pages/<Feature>.tsx       ← Page-level composition component
```

`src/components/common/` and `src/common/` hold truly shared primitives. `src/components/ui/` contains all shadcn/ui base components.

### State Flow

```
User Action (click/submit)
    ↓
Component → dispatch(thunk) via useAppDispatch
    ↓
RTK Thunk → calls API function (from features/<feature>/<feature>API.ts)
    ↓
Axios Instance (with token injection + 401 refresh interceptors)
    ↓
Backend REST API
    ↓
Response → RTK slice updates state (pending/fulfilled/rejected)
    ↓
Component re-renders via useAppSelector
```

### Data Flow Diagram

```
[Component]
    │ dispatch(someThunk(payload))
    ▼
[RTK Thunk]  ──── calls ────►  [API Module (axios)]  ──── HTTP ────► [Backend]
    │                                                                      │
    │ ◄──────────────────────────────────── response ◄────────────────────┘
    │
    ▼
[Slice extraReducers] update state
    │
    ▼
[useAppSelector in component] → re-render
```

### Hooks Architecture

| Hook                   | Location                     | Purpose                                                     |
|------------------------|------------------------------|-------------------------------------------------------------|
| `useAppSelector`       | `src/app/hooks.ts`           | Typed Redux selector                                        |
| `useAppDispatch`       | `src/app/hooks.ts`           | Typed Redux dispatch                                        |
| `useClientContext`     | `src/hooks/useClientContext.ts` | Multi-client context (selected client state)             |
| `useCampaignFlow`      | `src/hooks/useCampaignFlow.ts` | Campaign run-flow step actions and validation              |
| `useAutoSave`          | `src/hooks/useAutoSave.ts`   | Debounced auto-save of campaign flow state to localStorage  |
| `useEmailQuota`        | `src/hooks/useEmailQuota.ts` | Fetches and formats monthly email quota from API            |
| `useSelectedContacts`  | `src/hooks/useSelectedContacts.ts` | Contact selection state management for Run Campaign   |
| `use-toast`            | `src/hooks/use-toast.ts`     | shadcn toast hook                                           |
| `use-mobile`           | `src/hooks/use-mobile.tsx`   | Responsive breakpoint detection                             |

---

## 5. Folder Structure Breakdown

### `src/api/`

| File            | Responsibility                                                                   |
|-----------------|----------------------------------------------------------------------------------|
| `axios.ts`      | Creates the shared Axios instance with base URL, timeout (100s), auth header injection, and 401 refresh-retry interceptor |
| `endpoints.ts`  | Central registry of all API endpoint URLs, parameterized with env variables      |

### `src/app/`

| File               | Responsibility                                           |
|--------------------|----------------------------------------------------------|
| `ReduxProvider.tsx`| Wraps the app in the Redux `<Provider>`                  |
| `hooks.ts`         | Exports typed `useAppDispatch` and `useAppSelector`      |
| `middleware.ts`    | Custom Redux middleware (if any)                         |
| `index.ts`         | Re-exports from `app/`                                   |

### `src/features/`

Each feature sub-folder follows this convention:

```
features/<feature>/
  ├── <feature>API.ts      # Raw axios calls (no Redux)
  ├── <feature>Slice.ts    # RTK createSlice (state shape + reducers)
  └── <feature>Thunks.ts  # createAsyncThunk wrappers calling the API
```

| Feature                | Key Slice State                                                         |
|------------------------|-------------------------------------------------------------------------|
| `auth`                 | `user`, `token`, `refreshToken`, `isAuthenticated`, `isLoading`         |
| `dashboard`            | Campaign metrics, trends, sender list, tags, event scores               |
| `campaigns`            | Campaign list, loading, pagination                                       |
| `createCampaigns`      | Campaign creation form state                                             |
| `runCampaign`          | 6-step wizard state: `currentStep`, `campaignData`, `audienceSelection`, `campaignGeneratedEmail`, `followUpConfig`, drafts, contacts |
| `audience`             | Audience groups, contacts                                                |
| `templates`            | Email template list and editor state                                     |
| `integration`          | OAuth sign-in URL, code verifier, connection status                      |
| `operationalAnalytics` | Analytics data and report generation state                               |
| `UsersAndRoles`        | Users, Roles, Departments, AccountInfo (four separate slices)            |

### `src/components/`

| Sub-folder       | Responsibility                                                             |
|------------------|----------------------------------------------------------------------------|
| `Layout/`        | `AppLayout`, `AppSidebar`, `ClientSelector`, `EmailQuotaBadge`, `ProfileDropdown`, `AccountInfo` |
| `campaign/`      | All components used in the 6-step Run Campaign wizard                      |
| `audience/`      | `AudienceGroupsList`, `AddAudienceGroupForm`, `AudienceGroupDetail`        |
| `templates/`     | `TemplateBuilder`, `TemplatesList`, `TemplateViewer`, `TemplateAnalytics`, `builder/` (block editor) |
| `Dashboard/`     | Dashboard charts, filters, KPI cards                                       |
| `auth/`          | Login, register, reset-password forms                                      |
| `users/`         | User table, `CreateRolePage`, `CreateDepartmentForm`, role/permission forms |
| `common/`        | `ConfirmationDialog` — shared confirmation modal                           |
| `ui/`            | All shadcn/ui primitives (Button, Dialog, Input, Tabs, etc.)               |
| `settings/`      | Settings page sections                                                     |
| `ErrorBoundary.tsx` | React error boundary wrapping routes                                    |

### `src/lib/`

| File                  | Responsibility                                                         |
|-----------------------|------------------------------------------------------------------------|
| `Function.ts`         | `Functions.hasPermission(resource, action)` — JWT-based permission check |
| `permission-utils.ts` | TypeScript interfaces for `RolePermissions` and `Role`                 |
| `auth-utils.ts`       | Email/password validation, password strength scoring                   |
| `crypto-utils.ts`     | AES encrypt/decrypt via `crypto-js`                                    |
| `utils.ts`            | `cn()` — Tailwind class merge utility (clsx + tailwind-merge)          |
| `date-utils.ts`       | Date formatting helpers using `date-fns`                               |
| `user.ts`             | `getUserIdFromStorage()` — extracts user_id from localStorage          |
| `navigation.ts`       | Navigation helpers                                                     |
| `*-api.ts`            | Thin API wrappers (some use axios directly outside Redux, e.g., dashboard-api, audience-api) |
| `template-blocks.ts`  | Block schema definitions for the template builder                      |
| `template-renderer.ts`| Renders template blocks to HTML for preview/export                     |

### `src/pages/`

Each file is a page-level composition component with minimal logic, delegating to feature components:

```
Dashboard.tsx, Campaigns.tsx, CreateCampaign.tsx, RunCampaign.tsx,
Audiences.tsx, Templates.tsx, TemplateEdit.tsx,
UsersRolesPage.tsx, CreateUser.tsx, ViewUser.tsx,
Settings.tsx, Analytics.tsx, Login.tsx,
RegisterPageWithRouter.tsx, ResetPassword.tsx,
IntegrationCallback.tsx, NotFound.tsx, Index.tsx
```

### `src/types/`

| File                  | Contents                                                      |
|-----------------------|---------------------------------------------------------------|
| `authTypes.ts`        | `User`, `AuthState`, `LoginCredentials`, `RegisterCredentials`|
| `campaign.ts`         | `CreateCampaignData`, campaign-related interfaces             |
| `audience.ts`         | `AudienceSelection`, group/contact interfaces                 |
| `email-generation.ts` | `GeneratedEmail`, `EmailGenerationPrompt`                     |
| `follow-up.ts`        | `FollowUpConfiguration`                                       |
| `draft.ts`            | `Draft` interface for campaign drafts                         |
| `dashboard.ts`        | Dashboard metric types                                        |
| `business.ts`         | Business-level shared types                                   |
| `api.types.ts`        | Generic API response wrappers                                 |

---

## 6. Routing System

### Approach

React Router DOM v6 with `<BrowserRouter>` and `<Routes>`. All page components are **lazily loaded** via `React.lazy()` with `<Suspense fallback={<LoadingSpinner />}>`.

### Route Organization

Defined entirely in `src/App.tsx`:

```tsx
<Routes>
  {/* Public routes */}
  <Route path="/login"    element={<Login />} />
  <Route path="/register" element={<Register />} />
  <Route path="/reset-password" element={<ResetPassword />} />

  {/* Root redirect — sends user to first permitted route */}
  <Route path="/" element={<RootRedirect />} />

  {/* Permission-protected routes (wrapped in AppLayout) */}
  <Route path="/dashboard"   element={<PermissionBasedRoute resource="dashboard" action="read"><AppLayout><Dashboard /></AppLayout></PermissionBasedRoute>} />
  <Route path="/campaigns"   element={<PermissionBasedRoute resource="campaign" action="read">...</PermissionBasedRoute>} />
  <Route path="/audiences"   element={<PermissionBasedRoute resource="audience" action="read">...</PermissionBasedRoute>} />
  <Route path="/templates"   element={<PermissionBasedRoute resource="email_template" action="read">...</PermissionBasedRoute>} />
  <Route path="/users-roles" element={<PermissionBasedRoute resource="user" action="read">...</PermissionBasedRoute>} />
  <Route path="/run-campaign" element={<PermissionBasedRoute resource="run_campaign" action="run_campaign">...</PermissionBasedRoute>} />
  <Route path="/analytics"   element={<PermissionBasedRoute resource="analytics" action="read">...</PermissionBasedRoute>} />
  <Route path="/settings"    element={<PermissionBasedRoute resource="settings" action="read">...</PermissionBasedRoute>} />
  <Route path="*"            element={<NotFound />} />
</Routes>
```

### Protected Routes

Two route guard components exist:

#### `ProtectedRoute` (`src/routes/ProtectedRoute.tsx`)

Role-hierarchy-based guard. Accepts `requiredRole` prop (`superadmin` > `admin` > `manager` > `user`). Redirects to `/login` if unauthenticated, `/unauthorized` if insufficient role.

#### `PermissionBasedRoute` (`src/routes/PermissionBasedRoute.tsx`)

Fine-grained JWT-permission-based guard. Accepts `resource` and `action` props. Internally calls `Functions.hasPermission()` which reads and decodes the JWT from `localStorage`. Falls back to the first accessible route, or `/unauthorized` if no route is accessible.

### Navigation Flow

1. User opens app → `RootRedirect` checks auth state.
2. If unauthenticated → redirected to `/login`.
3. After login → `getFirstAccessibleRoute()` scans the navigation items list and returns the first route the JWT grants permission to access.
4. Sidebar items are also dynamically filtered by `Functions.hasPermission()` — unauthorized items are hidden, not just disabled.

---

## 7. Authentication & Authorization

### Login Flow

```
User enters credentials → POST /v2/login
    → Response: { token, first_name, last_name, email }
    → JWT decoded client-side: extracts role, user_id, permissions
    → Stored in localStorage:
        authToken   = JWT access token
        userData    = { id, user_id, firstName, lastName, email }
    → Redux authSlice updated: isAuthenticated = true, user = decoded payload
    → Navigated to first accessible route
```

### Token Handling

- **Access token** stored as `authToken` in `localStorage`.
- **Refresh token** stored as `refreshToken` in `localStorage` (if backend provides it — currently noted as pending via `// Note: Your API doesn't return refreshToken`).
- Token decoded client-side with `atob(token.split('.')[1])` to extract `role`, `permissions`, `user_id`, `exp`.

### Session Handling

- `sessionExpiresAt` is extracted from the JWT `exp` field and tracked in Redux state.
- On app reload, `authSlice` initial state re-hydrates from `localStorage.getItem('authToken')`.
- On 401 response, the Axios interceptor attempts a token refresh via `refreshAuthToken` thunk. If that fails, `forceLogout()` is dispatched and the user is redirected to `/login`.

### Permission System

Permissions are embedded in the JWT payload as an object keyed by resource:

```json
{
  "permissions": {
    "dashboard": "r",
    "campaign": "c,r,u,d",
    "audience": "r,c",
    "users_and_roles": "r",
    "run_campaign": "rc",
    "email_template": "c,r,u,d"
  }
}
```

`Functions.hasPermission(resource, action)` in `src/lib/Function.ts` maps resource names and CRUD actions to the token's shorthand format (`c`, `r`, `u`, `d`, `rc`) and checks inclusion.

### Logout

`logoutUser` thunk is dispatched → clears `authToken`, `refreshToken`, `userData` from `localStorage` → dispatches `resetStore()` to reset all Redux slices to initial state → redirects to `/login`.

### Security Concerns (Current State)

- **Hardcoded AES secret key** in `src/lib/crypto-utils.ts`: `const SECRET_KEY = "your-secret-key"` — this must be replaced with an environment-injected secret or removed entirely.
- Tokens stored in `localStorage` are vulnerable to XSS. Consider `httpOnly` cookies.
- `console.log` statements present in `authThunks.ts` (login response, role normalization) — these should be removed before production.

---

## 8. API Layer Documentation

### Architecture

```
src/api/axios.ts          → Shared Axios instance (singleton)
src/api/endpoints.ts      → All endpoint URL constants
src/features/<f>/<f>API.ts → API functions calling axiosInstance
src/features/<f>/<f>Thunks.ts → RTK thunks wrapping the API functions
src/lib/*-api.ts          → Some features have additional direct API helpers outside RTK
```

### Base Configuration (`src/api/axios.ts`)

```ts
const axiosInstance = axios.create({
  baseURL: import.meta.env.VITE_REACT_APP_BASE_API || '/api',
  timeout: 100000,  // 100 seconds
  headers: { 'Content-Type': 'application/json' },
});
```

### Request Interceptor

Attaches the JWT from `localStorage` to every request:

```ts
config.headers.Authorization = `Bearer ${localStorage.getItem('authToken')}`;
```

### Response Interceptor

- **401 errors**: Attempts to refresh the token via `refreshAuthToken` thunk. If refresh succeeds, retries the original request. If refresh fails, dispatches `forceLogout()`.
- **403 errors**: Rethrows a normalized `Error` object.
- **All errors**: Normalized through `toError()` helper — extracts `response.data.message` or `response.data.error[0]` as the error message string.

### Endpoint Registry (`src/api/endpoints.ts`)

Two base URLs are configured:

| Variable                        | Used For                          |
|---------------------------------|-----------------------------------|
| `VITE_REACT_APP_BASE_API`       | All core app APIs                 |
| `VITE_REACT_APP_BASE_API_TRACKER` | Dashboard tracking/event APIs   |

Key endpoint groups: `AUTH`, `USERS`, `ROLES`, `DASHBOARD`, `OPERATIONAL_ANALYTICS`, `CAMPAIGNS`, `RUN_CAMPAIGN`, `AUDIENCE`, `TEMPLATES`, `INTEGRATIONS`, `MARKET`.

### Sample API Flow (Run Campaign — Send Email)

```
User clicks "Send Now"
  → RunCampaign.tsx dispatches sendEmailThunk(payload)
  → runCampaignsThunk.ts calls runCampaignsApi.sendEmail(payload)
  → axiosInstance.post(API_ENDPOINTS.RUN_CAMPAIGN.SENT_EMAIL, payload)
  → Interceptor adds Bearer token
  → POST /send_emails
  → Response updates runCampaignSlice: emailSendSuccess = true
  → Component shows success via toast (sonner)
```

---

## 9. State Management

### Library

**Redux Toolkit (RTK)** — version 2.9.0. No `redux-persist`. No saga middleware. Thunk-based async via `redux-thunk` (included by RTK default).

### Store Structure (`src/store/store.ts`)

```ts
rootReducer = combineReducers({
  auth:                authReducer,
  dashboard:           dashboardReducer,
  createCampaign:      createCampaignReducer,
  getCampaigns:        getCampaignsReducer,
  getRunCampaigns:     runCampaignsSlice,
  getAudience:         audienceReducer,
  integration:         integrationReducer,
  usersSlice:          usersSlice,
  rolesSlice:          rolesSlice,
  departmentsSlice:    departmentsSlice,
  accountInfo:         accountInfoReducer,
  operationalAnalytics: operationalAnalyticsReducer,
  templates:           templateReducer,
})
```

### Reset Mechanism

A custom `RESET_STORE` action resets all slices to their initial state. This is dispatched on logout:

```ts
export const resetStore = () => ({ type: 'RESET_STORE' });
```

The `rootReducer` intercepts this action and passes `undefined` as state to `appReducer`, triggering all `initialState` resets.

### Async State Pattern

Every feature slice follows this pattern:

```ts
interface FeatureState {
  data: SomeType[];
  loading: boolean;
  error: string | null;
}

// extraReducers:
.addCase(fetchSomething.pending,   (state) => { state.loading = true; state.error = null; })
.addCase(fetchSomething.fulfilled, (state, action) => { state.loading = false; state.data = action.payload; })
.addCase(fetchSomething.rejected,  (state, action) => { state.loading = false; state.error = action.error.message; })
```

### Global vs. Local State Strategy

- **Redux (global):** Campaign wizard state, auth, all server-fetched data, UI flags for loading/error
- **React state (`useState`):** Component-local UI state (dialog open/close, form field values before submission)
- **TanStack Query:** Used selectively in some areas (not the primary data-fetching layer)
- **Context API:** `ClientContext` for client selector; `CampaignFlowContext` exists as a stub (real state migrated to RTK `runCampaignsSlice`)

---

## 10. Reusable Components

### Layout Shell — `AppLayout`

All authenticated pages render inside `AppLayout`:

```tsx
<SidebarProvider>
  <AppSidebar />          {/* Collapsible navigation sidebar */}
  <header>
    <ClientSelector />    {/* Multi-client switcher dropdown */}
    <EmailQuotaBadge />   {/* Shows monthly email quota remaining */}
    <ProfileDropdown />   {/* User avatar, account info, logout */}
  </header>
  <main>{children}</main>
</SidebarProvider>
```

### `SimpleInfiniteTable` (`src/common/SimpleInfiniteTable.tsx`)

Generic infinite-scroll table using `IntersectionObserver`. Accepts:

| Prop            | Type                          | Purpose                                  |
|-----------------|-------------------------------|------------------------------------------|
| `columns`       | `TableColumn[]`               | Column definitions with optional `render` function |
| `data`          | `any[]`                       | Accumulated row data                     |
| `hasMore`       | `boolean`                     | Whether more pages exist                 |
| `loading`       | `boolean`                     | Initial load state                       |
| `loadingMore`   | `boolean`                     | Pagination load state                    |
| `onLoadMore`    | `() => void`                  | Callback to load next page               |
| `rowClassName`  | `(row) => string`             | Optional row-level CSS class             |

### `ConfirmationDialog` (`src/components/common/ConfirmationDialog.tsx`)

Shared destructive-action confirmation modal. Used before deleting campaigns, users, roles, etc.

### `StepIndicator` (`src/components/campaign/StepIndicator.tsx`)

Visual progress indicator for the Run Campaign 6-step wizard.

### `EmailEditor` (`src/components/campaign/EmailEditor.tsx`)

Rich text email body editor backed by Tiptap. Used in Step 4 of the Run Campaign wizard.

### `TemplateBuilder` (`src/components/templates/TemplateBuilder.tsx`)

Block-based visual email template editor using `@dnd-kit` for drag-and-drop block reordering. Block schemas defined in `src/lib/template-blocks.ts`.

### `ClientSelector` (`src/components/Layout/ClientSelector.tsx`)

Dropdown for switching between configured clients (hardcoded list in `useClientContext`). Drives the `ClientContext` which can be used to scope API calls.

### shadcn/ui Components (`src/components/ui/`)

Full shadcn/ui component set is installed: Button, Dialog, Sheet, Input, Select, Tabs, Table, Badge, Toast, Tooltip, Popover, Sidebar, Card, Accordion, Calendar, Checkbox, DropdownMenu, etc. These are directly editable source files (not an npm-imported package).

---

## 11. Major Business Features

### 11.1 Campaigns Management

| Attribute      | Detail                                                              |
|----------------|---------------------------------------------------------------------|
| **Purpose**    | List, view, create, and delete marketing email campaigns            |
| **Pages**      | `src/pages/Campaigns.tsx`, `src/pages/CreateCampaign.tsx`, `src/pages/CampaignDetail.tsx` |
| **Feature**    | `src/features/campaigns/`, `src/features/createCampaigns/`         |
| **API Deps**   | `CAMPAIGNS.*` endpoints: `CAMP_DATA`, `CREATE_CAMP`, `DELETE_CAMP`, `ALL_CAMPAIGNS` |
| **Components** | Campaign list table, `CampaignDetailsForm`, delete confirmation     |
| **Key Logic**  | Campaign list fetched on page load. Delete uses a two-step confirmation (ConfirmationDialog). Campaign detail shows run history. |

### 11.2 Run Campaign Wizard (Core Feature)

| Attribute      | Detail                                                               |
|----------------|----------------------------------------------------------------------|
| **Purpose**    | 6-step guided workflow to configure and launch an email campaign     |
| **Page**       | `src/pages/RunCampaign.tsx`                                          |
| **Feature**    | `src/features/runCampaign/`                                          |
| **State**      | Entirely in `getRunCampaigns` RTK slice                              |
| **API Deps**   | `RUN_CAMPAIGN.*` — associated data, contacts by groups, audience preview, industry/domain lists, AI email generation, follow-up generation, send/schedule email, template list, draft operations |

**6-Step Breakdown:**

| Step | Component                    | Purpose                                                      |
|------|------------------------------|--------------------------------------------------------------|
| 1    | `CampaignDetailsForm`        | Campaign name, sender, audience source (CSV or group)        |
| 2    | `AudiencePreview`            | Contact list from selected audience groups                   |
| 3    | `SelectedAudiencePreview`    | Normalize and filter contacts; confirm final send list        |
| 4    | `EmailEditor`                | AI-generate or manually write email body; template selection  |
| 5    | `FollowUpConfigurator`       | Configure follow-up email(s) and schedule delays              |
| 6    | `CampaignSuccess`            | Final review; "Send Now" or "Schedule" launch                |

**Draft System:** At any step, a user can save a draft (named). Drafts are stored server-side via `DRAFT_OPERATIONS` endpoint and listed via `DRAFT_LIST`. The "Run Again" pattern loads a draft and clears `draftId` so saving creates a new record.

**Auto-Save:** `useAutoSave` hook saves the current wizard state to `localStorage` every 30 seconds as a client-side fallback.

### 11.3 Audience Management

| Attribute      | Detail                                                               |
|----------------|----------------------------------------------------------------------|
| **Purpose**    | Manage contact groups for campaign targeting                         |
| **Page**       | `src/pages/Audiences.tsx`                                            |
| **Feature**    | `src/features/audience/`                                             |
| **Components** | `AudienceGroupsList`, `AddAudienceGroupForm`, `AudienceGroupDetail`  |
| **API Deps**   | `AUDIENCE.*` endpoints                                               |
| **Key Logic**  | Groups contain contacts. Contacts can be imported via CSV upload in the Run Campaign wizard (`FileUpload` component). |

### 11.4 Email Templates

| Attribute      | Detail                                                                    |
|----------------|---------------------------------------------------------------------------|
| **Purpose**    | Create and manage reusable email HTML templates                           |
| **Pages**      | `src/pages/Templates.tsx`, `src/pages/TemplateEdit.tsx`                   |
| **Feature**    | `src/features/templates/`                                                 |
| **Components** | `TemplateBuilder`, `TemplatesList`, `TemplateViewer`, `TemplateAnalytics`, `builder/` |
| **API Deps**   | `RUN_CAMPAIGN.TEMPLATE_LIST`, custom template endpoints                   |
| **Key Logic**  | Block-based drag-and-drop builder (`@dnd-kit`). Blocks defined in `template-blocks.ts`. Blocks rendered to HTML via `template-renderer.ts`. Rich text via Tiptap. DOMPurify used to sanitize rendered HTML. |

### 11.5 Dashboard & Analytics

| Attribute      | Detail                                                               |
|----------------|----------------------------------------------------------------------|
| **Purpose**    | Campaign performance KPIs, event trends, cost tracking               |
| **Page**       | `src/pages/Dashboard.tsx`                                            |
| **Feature**    | `src/features/dashboard/`                                            |
| **API Deps**   | `DASHBOARD.*` (tracker API): event_count, event_trends, all_sender_list, all_camp_tags_list, eventScoreByEmail, eventreport, infraCost, campaignreport |
| **Charts**     | Recharts (trend lines) + react-apexcharts (KPI gauges/bars)          |
| **Key Logic**  | Dashboard has its own `TRACKER_API_BASE_URL` (separate from core API). Filters by date range, sender, campaign tags. |

| Attribute      | Detail                                                               |
|----------------|----------------------------------------------------------------------|
| **Purpose**    | Operational analytics (email delivery, bounce, open reports)         |
| **Page**       | `src/pages/Analytics.tsx`                                            |
| **Feature**    | `src/features/operationalAnalytics/`                                 |
| **API Deps**   | `OPERATIONAL_ANALYTICS.GET_DATA`, `GENERATE_REPORT`                  |

### 11.6 Users & Roles Management

| Attribute      | Detail                                                                |
|----------------|-----------------------------------------------------------------------|
| **Purpose**    | Full CRUD for users, roles (with permission matrix), and departments  |
| **Pages**      | `src/pages/UsersRolesPage.tsx`, `CreateUser.tsx`, `ViewUser.tsx`, `CreateUserRolePassword.tsx` |
| **Feature**    | `src/features/UsersAndRoles/` (4 slices: User, Role, Department, AccountInfo) |
| **Components** | `CreateRolePage`, `CreateDepartmentForm`, `EditRoleForm`, user tables  |
| **API Deps**   | `USERS.*`, `ROLES.*`, department endpoints                            |
| **Key Logic**  | Role creation uses a permission matrix UI to set CRUD flags per resource. These are stored back to the backend and embedded in JWT on next login. User invitation flow sends a "create password" email link. |

### 11.7 Integrations

| Attribute      | Detail                                                                |
|----------------|-----------------------------------------------------------------------|
| **Purpose**    | Connect external email/data providers via OAuth                       |
| **Pages**      | `src/pages/Integrations.tsx`, `src/pages/IntegrationCallback.tsx`     |
| **Feature**    | `src/features/integration/`                                           |
| **API Deps**   | `INTEGRATIONS.*` — OAuth sign-in URL generation, token exchange       |
| **Key Logic**  | PKCE-style flow: backend generates sign-in URL + code verifier stored in Redux. `IntegrationCallback` page handles OAuth redirect with code exchange. |

### 11.8 Settings

| Attribute      | Detail                                                          |
|----------------|-----------------------------------------------------------------|
| **Purpose**    | Account information, password change                            |
| **Page**       | `src/pages/Settings.tsx`                                        |
| **Feature**    | `src/features/UsersAndRoles/AccountInfoSlice.ts`                |
| **Components** | `AccountInfo`, `ChangePasswordDialog`                           |

---

## 12. Forms & Validation

### Form Library

**React Hook Form** (`react-hook-form` ^7.53.0) with **Zod** (`zod` ^3.23.8) schema validation via `@hookform/resolvers/zod`.

### Pattern

```tsx
const schema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Minimum 8 characters'),
});

const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
});
```

### Shared Form Utilities

- `src/lib/auth-utils.ts` — `validateEmail()`, `validatePasswordStrength()` (score 0–4, feedback array)
- shadcn/ui `Form`, `FormField`, `FormItem`, `FormLabel`, `FormMessage` components wrap RHF

### Dynamic Forms

The permission matrix in `CreateRoleForm` / `EditRoleForm` dynamically renders checkbox groups for each resource/action combination.

---

## 13. UI & Styling System

### Styling Architecture

**Tailwind CSS** is the primary styling system. All design tokens (colors, border radius, spacing) are defined as CSS custom properties in `src/index.css` and consumed by Tailwind via HSL variable references in `tailwind.config.ts`.

### Theme

```ts
// tailwind.config.ts
colors: {
  background: 'hsl(var(--background))',
  foreground: 'hsl(var(--foreground))',
  primary: { DEFAULT: 'hsl(var(--primary))', ... },
  // ... full shadcn/ui design token set
}
```

Dark mode is supported via the `class` strategy (`darkMode: ["class"]`).

### Component Layer Stack

```
shadcn/ui (Radix primitives + Tailwind classes)   ← Primary components
    ↕
MUI (Material UI v7)                               ← Some data-heavy components
    ↕
Custom components in src/components/               ← Business-specific wrappers
```

### CSS Utilities

- `src/lib/utils.ts` exports `cn(...inputs)` — the standard Tailwind class merge pattern used in every component.
- `tailwindcss-animate` for transition animations.
- `@tailwindcss/typography` for rich text areas (template/email preview).

### Responsive Strategy

- `use-mobile.tsx` hook detects viewport below `768px`.
- Tailwind responsive prefixes (`sm:`, `md:`, `lg:`) used throughout.
- Sidebar uses shadcn/ui `SidebarProvider` with a default open state.

---

## 14. Performance Optimizations

### Lazy Loading

All page components are code-split and lazy-loaded:

```tsx
const Dashboard = React.lazy(() => import("./pages/Dashboard"));
// Wrapped in <Suspense fallback={<LoadingSpinner />}>
```

### Memoization

- `useCallback` used extensively in hooks (`useCampaignFlow`, `useAutoSave`, `useEmailQuota`) to stabilize function references.
- `React.useMemo` used in `ClientProvider` to prevent unnecessary context re-renders.

### Debouncing / Auto-save

`useAutoSave` triggers a save to `localStorage` every 30,000ms (30s) via `setTimeout` — not debounced per-keystroke, preventing excessive writes.

### Infinite Scrolling

`SimpleInfiniteTable` uses `IntersectionObserver` on a sentinel `<div>` at the bottom of the table to trigger `onLoadMore()` when it enters the viewport.

### Pagination

API calls for campaign lists, user lists, and audience lists use server-side pagination. The `SimpleInfiniteTable` component accumulates results client-side.

### DOMPurify Sanitization

Before rendering user-generated email HTML in previews, content is passed through `DOMPurify.sanitize()` to prevent XSS.

---

## 15. Environment Configuration

### Environment Variables

Create a `.env` file at the project root. Do not commit secrets.

```env
# Primary backend API base URL
VITE_REACT_APP_BASE_API=https://api.your-domain.com

# Tracking/analytics API base URL (may be a separate service)
VITE_REACT_APP_BASE_API_TRACKER=https://tracker.your-domain.com
```

All Vite env variables must be prefixed with `VITE_` to be accessible in the browser bundle via `import.meta.env`.

### Fallback Defaults

```ts
// src/api/axios.ts
baseURL: import.meta.env.VITE_REACT_APP_BASE_API || '/api'

// src/api/endpoints.ts
const BASE_URL = import.meta.env.VITE_REACT_APP_BASE_API || 'http://localhost:3000';
const TRACKER_API_BASE_URL = import.meta.env.VITE_REACT_APP_BASE_API_TRACKER || 'http://localhost:3000';
```

Both APIs default to `http://localhost:3000` for local development.

### Config Files

| File              | Purpose                                              |
|-------------------|------------------------------------------------------|
| `vite.config.ts`  | Vite build config; `@` alias; React plugin           |
| `vitest.config.ts`| Test environment config; jsdom; coverage settings    |
| `tsconfig.json`   | Root TypeScript references config                    |
| `tsconfig.app.json`| App-specific TypeScript compiler options            |
| `components.json` | shadcn/ui CLI configuration (component registry)     |
| `postcss.config.js`| PostCSS with Tailwind and Autoprefixer              |
| `.env` (not committed) | Runtime environment variables                   |

---

## 16. Build & Run Instructions

### Prerequisites

- Node.js ≥ 18 (project uses `import.meta.env`; Node 20+ recommended)
- npm ≥ 9

### Installation

```bash
npm install
```

### Development Server

```bash
npm run dev
```

Starts the Vite dev server on `http://localhost:5173` (default) with HMR.

### Production Build

```bash
npm run build
```

Outputs optimized static files to `dist/`. Uses Vite's Rollup bundler with tree shaking and code splitting.

### Preview Production Build Locally

```bash
npm run preview
```

Serves the `dist/` folder locally to verify the production build.

### Testing

```bash
# Run all tests once
npm test

# Run tests in watch mode
npm run test:watch

# Run with coverage report
npm run test:coverage

# Clean coverage dir and re-run
npm run test:coverage:clean

# Interactive test UI
npm run test:ui
```

### Troubleshooting Setup

| Issue                           | Solution                                                                 |
|---------------------------------|--------------------------------------------------------------------------|
| Port 5173 in use                | `vite --port 3001` or kill the process using the port                   |
| API 401 on startup              | Ensure `VITE_REACT_APP_BASE_API` points to a running backend             |
| Module not found errors         | Run `npm install` again; check for Node/npm version mismatches           |
| Blank page after build          | Check `nginx.conf` has `try_files $uri /index.html` for SPA fallback    |
| Test failures on CI             | Ensure `jsdom` is available; check `vitest.config.ts` for env settings  |

---

## 17. Deployment Flow

### Docker Build

```bash
# Build the Docker image
docker build -t market-minder-frontend .

# Run the container
docker run -p 80:80 market-minder-frontend
```

**Dockerfile:**

```dockerfile
FROM nginx:1.25.5-alpine
COPY dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

The build is a **two-step process**: first `npm run build` to generate `dist/`, then Docker copies `dist/` into the Nginx image.

### Nginx Configuration

```nginx
server {
    listen 80;
    location / {
        root /usr/share/nginx/html;
        index index.html index.htm;
        try_files $uri $uri/ /index.html =404;
    }
}
```

The `try_files` directive ensures all React Router routes fall back to `index.html` (critical for SPA routing).

### Deployment Steps

1. Set environment variables (or inject them at build time)
2. `npm run build` — generates `dist/`
3. `docker build -t market-minder-frontend .`
4. Push image to container registry
5. Deploy container to hosting environment (Kubernetes, ECS, etc.)

> **Note:** No CI/CD pipeline configuration (`.github/workflows`, `Jenkinsfile`, etc.) is present in the repository. CI/CD is likely managed externally.

---

## 18. Error Handling & Logging

### Error Boundary

`src/components/ErrorBoundary.tsx` — a React class component implementing `componentDidCatch`. Wraps the route tree to catch runtime render errors and display a fallback UI.

### API Error Handling

- All Axios errors are normalized by the `toError()` helper in `src/api/axios.ts`.
- Thunks use `rejectWithValue` to pass structured error messages into Redux state.
- Components display errors from `state.<feature>.error` with inline error messages or toast notifications.

### Toast / Notification Systems

Two toast libraries coexist:

| Library          | Import Location                  | Usage                                         |
|------------------|----------------------------------|-----------------------------------------------|
| `sonner`         | `import { toast } from 'sonner'` | Primary — used in RunCampaign, most features  |
| `shadcn Toaster` | `useToast()` hook                | Secondary — some older components             |

Both `<Toaster />` and `<Sonner />` are mounted in `App.tsx`.

### Console Logging

Multiple `console.log` and `console.error` calls exist in production code paths (notably in `authThunks.ts`, `authSlice.ts`, `Function.ts`). These should be stripped before production deployment with a linting rule or build-time transform.

---

## 19. Coding Standards & Best Practices

### Naming Conventions

| Element              | Convention                                              | Example                        |
|----------------------|---------------------------------------------------------|--------------------------------|
| React Components     | PascalCase                                              | `CampaignDetailsForm`          |
| Hooks                | camelCase with `use` prefix                             | `useAutoSave`                  |
| Redux Slices         | camelCase file names                                    | `runCampaignsSlice.ts`         |
| Redux Thunks         | camelCase, verb-noun pattern                            | `generateEmailThunk`           |
| Type Interfaces      | PascalCase                                              | `CreateCampaignData`           |
| Utility functions    | camelCase                                               | `cn()`, `encryptData()`        |
| API endpoint keys    | SCREAMING_SNAKE_CASE                                    | `RUN_CAMPAIGN.SENT_EMAIL`      |
| Path alias           | `@/` for `src/`                                         | `import { cn } from '@/lib/utils'` |

### File Organization

- One component per file.
- Feature code co-located with its slice and thunks in `src/features/<feature>/`.
- Types defined in `src/types/` and imported across features.
- No circular imports — thunks import API modules; slices do not import thunks.

### Component Patterns

- Functional components only. No class components (except `ErrorBoundary`).
- Props typed via TypeScript interfaces, not `PropTypes`.
- Destructuring props in function signatures.
- `React.lazy` + `Suspense` for all page-level components.

### Styling Convention

- Tailwind utility classes directly on JSX elements.
- `cn()` used for conditional class composition.
- No inline `style={}` props unless absolutely necessary.
- shadcn/ui component variants used via `class-variance-authority` (`cva`).

---

## 20. Known Issues / Technical Debt

### Critical Security Issues

| Issue                                  | Location                        | Risk Level |
|----------------------------------------|---------------------------------|------------|
| Hardcoded AES secret key               | `src/lib/crypto-utils.ts:3`     | **HIGH**   |
| JWT tokens stored in `localStorage`    | `src/api/axios.ts`, `authThunks`| **MEDIUM** |
| `console.log` of sensitive auth data   | `src/features/auth/authThunks.ts` (lines 27, 35, 36) | **MEDIUM** |

### Incomplete Implementations

| Issue                                              | Location                               |
|----------------------------------------------------|----------------------------------------|
| `src/server/Api.ts` — Entire file is placeholder stubs throwing errors | `src/server/Api.ts`       |
| `CreateRoleForm.tsx` — "Replace with actual API call" comment | `src/components/users/CreateRoleForm.tsx:150` |
| `EditRoleForm.tsx` — "Replace with actual API call" comment   | `src/components/users/EditRoleForm.tsx:155`  |
| Refresh token flow incomplete — backend does not return refresh token | `authThunks.ts:49, 96`       |
| `mapbox-gl` imported as dependency but usage is unclear               | `package.json`               |

### Architecture / Design Debt

| Issue                                                          | Notes                                          |
|----------------------------------------------------------------|------------------------------------------------|
| Dual toast libraries (`sonner` + shadcn `useToast`)            | Should standardize on one                      |
| Dual charting libraries (Recharts + ApexCharts)                | Increased bundle size                          |
| Dual UI libraries (shadcn/ui + MUI)                            | Inconsistent design system; large bundle       |
| `src/contexts/CampaignFlowContext.ts` — stub file              | Real state migrated to RTK but stub kept for test compatibility |
| `src/server/Api.ts` — dead code, never used in production     | Should be removed                              |
| Client list hardcoded in `useClientContext.ts`                 | Should come from API                           |
| `getRunCampaigns` slice key inconsistency (slice named `runCampaign`, store key `getRunCampaigns`) | Naming inconsistency |
| `usersSlice`, `rolesSlice`, `departmentsSlice` — inconsistent slice key naming (others use descriptive names) | Minor |

### Missing Features / Backend Dependencies

- Integration OAuth token refresh support
- Email scheduling (endpoint exists at `SCHEDULE_EMAIL` but scheduling UI may be partially implemented)
- Operational analytics report download (endpoint: `GENERATE_REPORT`)

---

## 21. Important Developer Notes

### Do Not Break

1. **The 401 refresh-retry flow** (`src/api/axios.ts` interceptors) — If modified incorrectly, users will be logged out on every token expiry without retry.
2. **`resetStore()` on logout** — All slice state must reset on logout. Any new slice added to the store must be handled by `combineReducers` so the `RESET_STORE` action clears it automatically.
3. **`PermissionBasedRoute` + sidebar filtering** — Both must use the same `Functions.hasPermission()` call. If you add a new route, add its permission check to both `App.tsx` route definition and `AppSidebar.tsx` navigation items.
4. **JWT decode in `authSlice` initialState** — On app load, user state is re-hydrated from the JWT in `localStorage`. If the token shape changes on the backend, `getUserFromToken()` in `authSlice.ts` must be updated.
5. **Draft system in Run Campaign** — The `draftId` logic distinguishes between "new campaign" and "editing a draft" — do not clear `draftId` unless intentionally creating a new record from a copy.

### Sensitive Modules

- `src/api/axios.ts` — Core HTTP layer; any change affects all API calls
- `src/features/auth/authSlice.ts` + `authThunks.ts` — Login/logout/session
- `src/lib/Function.ts` — Permission evaluation; errors here can lock users out of all routes
- `src/routes/PermissionBasedRoute.tsx` — Route guard; bugs here can expose protected content

### Common Mistakes to Avoid

- Adding new API calls directly in component files — always go through the `features/<feature>/API → Thunk → Slice` pattern.
- Using `any` type for API responses without later narrowing — leads to runtime errors.
- Importing from `src/server/Api.ts` — this is a dead stub, not the real API layer.
- Forgetting to handle `rejectWithValue` in thunks — unhandled rejections will not update `error` state in the slice.
- Using `console.log` for debugging in production code paths — use a proper logger or remove before PR.

---

## 22. Suggested Improvements

### Security

1. **Move tokens to `httpOnly` cookies** — Eliminate XSS risk of `localStorage`-based JWT storage.
2. **Remove hardcoded AES key** — Inject via env variable or remove `crypto-utils.ts` if not truly needed.
3. **Strip console logs** — Add `drop_console: true` to Vite build config for production.
4. **Content Security Policy headers** — Add CSP headers in `nginx.conf` to reduce XSS surface.

### Architecture

5. **Consolidate UI libraries** — Choose either shadcn/ui or MUI. Using both doubles the CSS payload and creates inconsistent UX.
6. **Consolidate toast systems** — Standardize on `sonner` and remove the shadcn toast hook.
7. **Replace dual charting** — Standardize on Recharts (lighter, better TypeScript support).
8. **Delete `src/server/Api.ts`** — Dead code; remove to reduce confusion.
9. **Move client list to API** — `useClientContext` clients array is hardcoded; should be fetched from backend.

### Performance

10. **Bundle analysis** — Run `npx vite-bundle-visualizer` to identify heavy packages (MUI alone is ~300KB gzipped).
11. **Virtualize long lists** — Consider `@tanstack/react-virtual` for contact lists that can have thousands of rows.
12. **Reduce Axios timeout** — 100-second timeout is excessive; most operations should use 15–30s.

### Developer Experience

13. **Add environment variable validation** — Use a library like `zod` to validate `import.meta.env` at startup and fail fast with clear error messages.
14. **Implement proper logging** — Replace all `console.log/error` with a structured logger that is silenced in production.
15. **Add E2E tests** — The `__tests__` suite covers unit/integration well; add Playwright tests for critical flows (login, run campaign, send email).

### Scalability

16. **Normalize Redux state** — Large entity lists (contacts, campaigns) could benefit from RTK's `createEntityAdapter` for O(1) lookups.
17. **Paginate aggressively** — Avoid loading all campaign/audience/contact data at once; enforce server-side pagination everywhere.

---

## 23. Appendix

### Important Commands

```bash
# Start development
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run all tests
npm test

# Run tests with coverage
npm run test:coverage

# Run tests in interactive UI
npm run test:ui

# Clean coverage and regenerate report
npm run test:coverage:clean

# Build Docker image (run npm run build first)
docker build -t market-minder-frontend .

# Run Docker container locally
docker run -p 80:80 market-minder-frontend
```

### Key Files Quick Reference

| File                              | What it does                                         |
|-----------------------------------|------------------------------------------------------|
| `src/App.tsx`                     | All route definitions; app entry layout              |
| `src/main.tsx`                    | React DOM root render                                |
| `src/store/store.ts`              | Redux store; all reducer registrations               |
| `src/api/axios.ts`                | Axios instance with interceptors                     |
| `src/api/endpoints.ts`            | All API URL constants                                |
| `src/lib/Function.ts`             | JWT permission checker (`Functions.hasPermission()`) |
| `src/routes/PermissionBasedRoute.tsx` | Route-level permission guard                    |
| `src/features/auth/authSlice.ts`  | Auth state; initializes from localStorage JWT        |
| `src/features/runCampaign/runCampaignsSlice.ts` | 6-step campaign wizard state           |
| `src/hooks/useCampaignFlow.ts`    | Campaign wizard step actions and validation          |
| `src/common/SimpleInfiniteTable.tsx` | Reusable infinite-scroll table                   |
| `src/lib/crypto-utils.ts`         | AES encryption (⚠️ hardcoded key — see Tech Debt)   |

### Common Debugging Tips

**User can't access a route after login:**
- Check the JWT `permissions` object (decode at [jwt.io](https://jwt.io))
- Verify `Functions.hasPermission(resource, action)` returns `true` for the route's resource/action pair
- Confirm `getFirstAccessibleRoute()` in `PermissionBasedRoute.tsx` has the correct route-to-resource mapping

**API calls returning 401:**
- Check `localStorage.getItem('authToken')` is set
- Check token expiry (`sessionExpiresAt` in Redux state)
- Verify the refresh token flow in `axios.ts` interceptor

**Redux state not resetting on logout:**
- Ensure the new slice is registered in `combineReducers` in `store.ts`
- The `RESET_STORE` action resets all slices automatically via passing `undefined` to `appReducer`

**Campaign wizard step not advancing:**
- Check `canProceedToStep()` validation in `useCampaignFlowValidation()`
- Check `getRunCampaigns` slice state for required fields

**Tests failing with module resolution errors:**
- Check `__mocks__/` for the relevant mock file
- Ensure the test file `vi.mock()`s the correct module path
- Check `vitest.config.ts` for alias configurations matching `vite.config.ts`

### Frequently Used Patterns

**Dispatch a thunk and handle result:**
```tsx
const dispatch = useAppDispatch();

const handleSubmit = async () => {
  const result = await dispatch(someThunk(payload));
  if (someThunk.fulfilled.match(result)) {
    toast.success('Done!');
  } else {
    toast.error(result.error?.message || 'Something went wrong');
  }
};
```

**Read from Redux state:**
```tsx
const campaigns = useAppSelector((state) => state.getCampaigns.campaigns);
const isLoading = useAppSelector((state) => state.getCampaigns.loading);
```

**Check permission in component:**
```tsx
import { Functions } from '@/lib/Function';

const canCreate = Functions.hasPermission('campaign', 'create');
```

**Tailwind conditional classes:**
```tsx
import { cn } from '@/lib/utils';

<div className={cn('base-class', isActive && 'active-class', isDisabled && 'opacity-50')} />
```

---

*This document was generated from direct codebase analysis. Update it when major architectural changes are made.*
