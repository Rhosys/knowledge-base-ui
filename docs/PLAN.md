# Knowledge Base UI — Plan

Web front end for the knowledge base. Mirrors `SES-Email-Adapter-UI`.

The overall plan (decisions, tenancy, backend, sanitizer, phases, Android) lives in **`knowledge-base-repository/docs/PLAN.md`**. This file covers only what is specific to this repo.

## 1. What this repo ships

| Path on `kb.rhosys.cloud` | Source | S3 bucket / prefix |
| --- | --- | --- |
| `/` | `landing/` (static) | landing bucket `v1/` |
| `/a/` | Vue 3 shell + SilverBullet client | web bucket `a/main/2026/` |
| `/pr/<slug>/` | PR preview of the same build | web bucket `pr/<slug>/` (30-day expiry) |

All AWS resources (buckets, CloudFront, DNS) are owned by the **backend** Tofu. This repo only reads them, as in SES.

## 2. App structure

- **Vue 3 shell** (Vite, Tailwind 4, Pinia, vue-router, TanStack Query, `@authress/login`). Same stack and config as SES UI. It handles:
  - Authress login (`login.rhosys.cloud`, KB application ID)
  - account picker
  - account settings
  - error pages
- **SilverBullet client** (upstream `silverbulletmd/silverbullet` `client/`, pinned to `3.0.1`) is built in CI and served under the app path. It is opened per account at `/a/accounts/{accountId}/`.
  - It talks to `https://kb.rhosys.cloud/api/accounts/{accountId}/` (`.fs`, `.config`, `.search`, …).
  - The shell hands it a fresh Authress token.
- **Upstream handling:** git subtree at `vendor/silverbullet`, plus a small patch set in `patches/`, rebased per upstream release:
  1. API base URL separate from UI base path.
  2. Bearer-token refresh hook.
  3. `/.events` SSE → WebSocket (`wss.kb.rhosys.cloud`).
  4. Large-file upload via presigned S3.
- **Open:** how the shell and the SilverBullet client share `/a/`. They have separate `index.html` and service-worker scopes. Proposed:
  - Shell at `/a/`.
  - SB client at `/a/accounts/*`, needing one extra rule in the backend's CloudFront SPA-rewrite function.
  - To be confirmed by a Phase 1 spike.

## 3. Infra + CI (copied from SES UI)

- `deploy/infra-outputs.tf`:
  - `terraform_remote_state` on `rhosys-opentofu-<account>-eu-central-1`, key `knowledge-base-repository/terraform.tfstate`
  - outputs `site_bucket_name`, `landing_bucket_name`, `cloudfront_distribution_id`
- `scripts/deploy-website.ts` and `scripts/deploy-landing.ts`:
  - aws-architect `publishWebsite`
  - same cache-control map (immutable `assets/`, SWR `index.html`, no-cache `sw.js`, `no-store` for PR previews)
- `.github/actions/setup`: Node 24, OIDC `GitHubActionsRole`, `npm ci`.
- `.github/workflows/build.yml`:
  - `pwa-e2e` and `e2e` jobs (Playwright container)
  - `build` job: compute prefix (`a/main/2026` or `pr/<slug>`) → read infra outputs → type-check, lint, vitest → build with:
    - `VITE_BASE_PATH`
    - `VITE_API_BASE_URL=https://kb.rhosys.cloud/api`
    - `VITE_API_WS_URL=wss://wss.kb.rhosys.cloud`
    - `VITE_AUTHRESS_LOGIN_URL=https://login.rhosys.cloud`
    - `VITE_AUTHRESS_APPLICATION_ID=<KB app id>`
  - then bundle-size advisory → publish website (+ landing on main) → CloudFront invalidation → job summary → PR preview comment.
- PWA via `vite-plugin-pwa` (injectManifest, generated icons), CSP in `index.html` (adds `kb.rhosys.cloud` / `wss.kb.rhosys.cloud`).

## 4. Phases (UI side)

| Phase | Deliverable |
| --- | --- |
| 0 | Vue 3 placeholder + landing page deployed to `/a/` and `/` via the pipeline above; Authress login works. |
| 1 | Account picker; SilverBullet client built from `vendor/` with patches 1, 2 and 4; served at `/a/accounts/{accountId}/`. |
| 2 | Patch 3 (WebSocket events). |
| 3 | Search UI wired to `/.search/*` (SB client already has the UI). |

## 5. Prerequisites

- Backend Phase 0 applied first (this repo reads its state).
- `GitHubActionsRole` trusts `Rhosys/knowledge-base-ui`.
- `AWS_ACCOUNT_ID` secret (and `POSTHOG_URL` if analytics are kept).
- KB Authress application ID.
