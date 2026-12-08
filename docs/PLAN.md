# Knowledge Base UI — Plan

Web shell for the knowledge base. Mirrors `SES-Email-Adapter-UI`.

The overall plan (decisions, SilverBullet integration, tenancy, sanitizer, audit, Android) is in **`knowledge-base-repository/docs/PLAN.md`**.

## 1. Scope of this repo

**This repo is the Vue 3 shell only.** The SilverBullet editor client is **not** built here:
- the upstream server serves its own client bundle and enforces a matching version;
- so it is built from the same fork commit, in `knowledge-base-repository`.

The shell provides:
- Authress login, exactly as SES UI:
  - `@authress/login` `LoginClient` in `src/lib/auth.ts`
  - `userSessionExists()` route guard
  - `LoginView` handling the OAuth callback
  - `InviteView` with `authenticate({ inviteId })`
  - `ensureToken()` + `Authorization: Bearer` for `/api/*`
  - `?token=` for the WebSocket
  - settings (devices, MFA, linked identities)
- account picker and account settings;
- space list, create, rename and delete, and members;
- opening a space is a plain link to the space URL on the same host. The SDK's `authorization` cookie is sent automatically (backend plan §4);
- the re-login target for expired sessions. One difference from SES: `LoginView` must `location.assign()` a `redirect` that points outside the Vue router base (a space path), because `router.replace()` only handles in-app paths.

| Path on `kb.rhosys.cloud` | Source | S3 bucket / prefix |
| --- | --- | --- |
| `/` | `landing/` | landing bucket `v1/` |
| `/a/` | Vue 3 shell | web bucket `a/main/2026/` |
| `/pr/<slug>/` | PR preview of the shell | web bucket `pr/<slug>/` |

Spaces themselves are served by the backend (origin per backend audit item A1).

## 2. Stack (same as SES UI)

- Vite, Vue 3, Tailwind 4, Pinia, vue-router, TanStack Query, `@authress/login`
- `vite-plugin-pwa`, CSP in `index.html`
- vitest, Playwright (`e2e` + `pwa-e2e`), eslint, prettier

## 3. Infra + CI (copied from SES UI)

- `deploy/infra-outputs.tf`: `terraform_remote_state` key `knowledge-base-repository/terraform.tfstate` → `site_bucket_name`, `landing_bucket_name`, `cloudfront_distribution_id`.
- `scripts/deploy-website.ts`, `scripts/deploy-landing.ts`: aws-architect, same cache-control map.
- `.github/actions/setup`, `.github/workflows/build.yml`:
  - Same jobs as SES UI.
  - Build env:
    - `VITE_API_BASE_URL=https://kb.rhosys.cloud/api`
    - `VITE_API_WS_URL=wss://wss.kb.rhosys.cloud`
    - `VITE_AUTHRESS_LOGIN_URL=https://login.rhosys.cloud`
    - `VITE_AUTHRESS_APPLICATION_ID=<KB app id>`

## 4. Phases

| Phase | Deliverable |
| --- | --- |
| 0 | Placeholder shell + landing deployed via the pipeline; Authress login works. |
| 1 | Accounts, spaces, members; hand-off into a space; re-login target. |

## 5. Prerequisites

- Backend Phase 0 applied first.
- `GitHubActionsRole` trusts `Rhosys/knowledge-base-ui`.
- `AWS_ACCOUNT_ID` secret.
- KB Authress application ID.

## 6. Open items affecting this repo

See backend plan §10:
- A1: space origin, which decides the hand-off URLs.
- A7: invites, account creation, billing.
- B7 (decided): no backend previews, same as SES; `/pr/<slug>/` previews cover the shell only.
