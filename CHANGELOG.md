# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- AgriforestryOS: `README.md` now describes the platform, not a fork (GOL-3726, restructure spec §E): how the stack divides the work (farmOS the ground record, Odoo the customer and the money, PostGIS/QGIS the map, MCP the interface), the repo layout including `apps/consult` and `labs/`, which pieces live in grove-sites, grove-odoo-modules, odoocker and AgenticOS, the release cadence, and a short repository-history note in place of "Fork Policy". The farmOS credit stays in the licence section. New `CLAUDE.md`: layout and owners, "default branch is `main`; `4.x` is archived", merge queue + changelog rule, and the train cadence. Docs only.
- AgriforestryOS: `consult-ci.yml` runs the consult Playwright flow (GOL-4095) as a new job, `Consult e2e (Playwright)`: install Chromium with deps, then `pnpm test:e2e` (fixture mode on port 3016, no Odoo, no secrets). It uses the same `apps/consult` path filter as the lint/test job and uploads traces on failure. The job is not required yet, so a red flow shows on the PR without blocking the merge queue. It can be added to `required-checks.json` once it has a clean track record.
- AgriforestryOS: `apps/consult` gets its working screens (GOL-3576, consult spec §D): a **Pipeline** of consult leads by stage with stage filters and New client, and a **client workspace** with Intake (client and land, ZIP zone lookup, travel estimate, goal module chips, areas table showing each practice's site needs and default infrastructure), Site (schematic map sized by acreage with wet areas hatched, site facts, walk checklist) and Design (plan versions, section editor with draft/edited/approved states, optional "why I changed it" note, "show draft" diff, approval lock; no generator). New typed client in `apps/consult/lib/consult-client/` maps to the grove_headless C.7 routes, and the browser only calls the app's own `/api/consult/*` routes (allowlisted, same-origin JSON only), so `ODOO_API_KEY` stays on the server. `CONSULT_FIXTURE=1` serves made-up clients from memory for local work and tests and is ignored in a production build. Where the C.7 routes do not yet carry a field the screens show, the app degrades and says so (README "Contract gaps"). Tests: vitest for the client, the BFF route, the intake form round trip and the areas table; one Playwright flow (`pnpm test:e2e`, not yet in CI). New env: optional `ODOO_TENANT_ID` (default `nursery`).
- AgriforestryOS: `apps/consult` — the Grove Consult staff dashboard (Next.js) moves here from grove-sites (GOL-3722, restructure spec §C1), copied from grove-sites `apps/consult` at `9301254`. It is now a standalone pnpm project with its own `package.json`, `pnpm-lock.yaml`, `tsconfig.json` and vitest config (no workspace); the Docker build context is `apps/consult`, and the server entry is `node server.js`. The app code (Cloudflare Access JWT gate, `/healthz`, placeholder shell) is unchanged. New `consult-ci.yml` (lint, type-check, `lib/access.test.ts`; runs on PRs, `merge_group` and main, and is declared in `required-checks.json` as `Consult CI (lint, type-check, test)`) and `consult-image.yml` (build, `/healthz` smoke plus 403 checks, Trivy HIGH/CRITICAL gate; on main pushes `ghcr.io/goldberry-playground/grove-consult:<sha>` and `:latest`, the same image name grove-sites published). `ownership.yml` gains the `apps-consult` partition (frontend-iris), `fix-touches-test.yml` counts `*.test.ts(x)` as tests, and Dependabot watches `apps/consult`.
- AgriforestryOS: `labs/` — the workshop prototypes on `lab.atthegrovenursery.com` (Cloudflare Pages `grove-lab`) are now in the repo and deployed by CI (GOL-3725, restructure spec §D). Recovered byte-for-byte from the live deployment: `labs/index.html` (Planner Workshop sheet), `labs/planner/index.html` (Grove Planner Lab), `labs/consult/index.html` (Grove Consult Flow), plus `_redirects` (`/feedback` → Odoo survey, 302) and `_headers` (`X-Robots-Tag: noindex`). New `labs-deploy.yml` runs `wrangler pages deploy` on pushes to `main` touching `labs/**` and on dispatch (`cloudflare/wrangler-action` **pinned to SHA `953926a`**, v4.1.3), then smoke-checks the live site. Dormant until secret `CF_PAGES_TOKEN` and variable `CF_ACCOUNT_ID` are set. `labs/README.md` covers the prototypes, the no-data note and teardown. `ownership.yml` gains the `labs` partition.
- AgriforestryOS: joins the agent pipeline (GOL-3721, restructure spec §B, supersedes GOL-2016). Ports the agent-ops workflows from grove-odoo-modules/grove-sites: `auto-approve.yml` (agent-review sign-off + all PR workflows green → enqueue into the merge queue; protected paths withheld by `scripts/ci/protected-paths-carveout.mjs`), `ci-autofix.yml` (ruff on changed `.py` files only), `ci-failure-router.yml` (shared grove-sites action **pinned to SHA `a80a81d`**, not `@main`; no-ops issue-based routing while GitHub Issues are disabled), `config-freeze.yml` + `.github/config-freeze.json`, and `fix-touches-test.yml` (Python + PHPUnit test globs). Adds `ownership.yml` (engineering-ada, frontend-iris, devops-terra). `protected-paths-guard.yml` is not ported: grove-sites removed it in GOL-2013, and the carve-out took over its job.
- AgriforestryOS: required-checks audit, needs-closure port (GOL-3360; re-cut from 4.x PR #35 onto the fresh `main`). `.github/scripts/audit-required-merge-group.py` is synced to the AgenticOS copy and now checks that every job in the transitive `needs:` of a required job is itself required. Otherwise a red non-required upstream SKIPS the dependent, and a skipped check satisfies branch protection, so the gate sees neither failure. It also flags a required job that an `if: github.event_name == ...` gate skips on `merge_group`. New `audit-required-merge-group.test.py` (10 cases, PyYAML only) runs before the static audit in `required-checks-audit.yml`. No live protection change.
- AgriforestryOS: restructure spec `docs/superpowers/specs/2026-11-01-consult-platform-restructure-design.md` is now on `main` (GOL-4032; re-cut of #39, which targeted the retired `4.x`). It records Josh's 2026-11-01 rulings that make this repo the Grove Consult platform, and it is the file #44 and #45 cite as "restructure spec". The fresh `main`, the agent pipeline and `labs/` were Train #5; the `apps/consult` move (§C) is Train #6. Docs only.

### Security

- AgriforestryOS: lockfile-only CVE bumps from the 2026-11-01 security scan (8 critical / 18 high → 0 / 0 in `trivy fs`). `mcp-server/uv.lock`: authlib 1.9.2, pyjwt 2.15.1, anyio 4.14.2, certifi 2026.10.23, cryptography 50.0.2, dnspython 2.9.1, joserfc 1.7.7, mcp 1.30.0, starlette 1.10.0. `sync-service/` and `postgis-etl/`: anyio 4.16.0, certifi 2026.10.23. `backup-service/`: urllib3 2.8.0. No `pyproject.toml` ranges changed; every service's pytest passes.

### Removed

- AgriforestryOS: deleted the dead `.github/workflows/deliver.yml` — a fork-inherited upstream release workflow that was already disabled and can never run here (wrong repo context); removing it de-noises the Actions tab and the required-checks audit.

### Fixed

- AgriforestryOS: the weekly required-checks reconcile reads live protection with the default `GITHUB_TOKEN` instead of the rejected `REQUIRED_CHECKS_ADMIN_TOKEN` secret, and a failed read is now an error instead of a skip. No live protection change.
- AgriforestryOS: docs audit 2026-12-06. `README.md`, `CLAUDE.md` and the two `docs/hosting/*-deploy.md` pages record Josh's 2026-12-04 ruling that the existing tailnet-only preprod host is the farmOS instance for now (no DigitalOcean droplet; the deploy pipelines stay unarmed). `apps/consult/README.md` marks the "Contract gaps" table as closed: the grove_headless consult routes on prod since Train #6 carry the steps list, plan read and approve, walk checklist, ZIP, `stage_since`, zone, `site_needs` and `actor`. Docs only.
- AgriforestryOS: docs audit 2026-12-03 (after Train #6). `README.md`, `CLAUDE.md` and `apps/consult/README.md` now say what is live: the consult image is published but the host is gated off in odoocker (`consult_enabled = false`, no `grove-consult-prod` app, no DNS record), and the farmOS preprod deploy is dormant (`DEPLOY_PREPROD_ENABLED` unset, no droplet). `apps/consult/README.md` no longer says the Playwright flow is outside `consult-ci.yml` (it joined in GOL-4095). Docs only.
- AgriforestryOS: Terraform `repo_branch` now defaults to `main` instead of the retired `4.x` (GOL-4066), in `infra/terraform/variables.tf` and the commented override in `terraform.tfvars.example`. A dev box built from defaults cloned a dead branch. Default only; nothing was applied.
- AgriforestryOS: docs audit 2026-11-18. The README no longer frames the repo as a farmOS fork (fresh `main`, tag `archive/farmos-fork`, default branch `main`, not `4.x`), points the local stack at `docker/`, and lists the MCP server's 8 tools; hosting and Terraform docs say preprod deploys on merge to `main` and that `drush updb` is the manual migrate workflow. Docs only.
- AgriforestryOS: post-review doc/comment cleanups for the preprod→prod pipeline — corrected a stale `docker-compose.prod.yml` reference in `docker/farmos.Dockerfile`, relabeled the "dev → prod" comparison in `docs/hosting/prod-deploy.md` to "preprod → prod", and added an ordering caution to `preprod-deploy.md` (arm `DEPLOY_PREPROD_ENABLED` only after the one-time farmOS install, so the first auto-deploy's health verify passes).

### Added

- AgriforestryOS: consult phase 1 A (GOL-3573) — the farmOS half of the internal consulting dashboard. Trees on a consulting client's land live in this one shared instance tagged tenure **`client`**, so home-farm counts, maps and harvest receipts stay the home farm's. `farm_syntropic`: a **Fungal** stratum term (`hook_install` seeds it, `farm_syntropic_update_8003` repairs existing sites, both idempotent); `client` added to the Tree `tenure` list (`Tree::tenureFieldAllowedValues()` + `farm_syntropic_update_8004`, a settings-only storage change that leaves rows untouched); new **`property`** (client parcel: client_name, Odoo opportunity + stock-location ids, active/archived status, boundary) and **`water`** (Point or Polygon) land asset bundles; kernel test over all three. `mcp-server`: `count_trees` / `query_trees` / `list_harvests` / `harvest_summary` gain an optional `tenure` filter and **exclude `client` by default** (tree tools keep NULL-tenure trees via an `OR(IS NULL, <> client)` group; harvest tools filter on the harvested asset's tenure); README + tests. `sync-service`: `determine_tenure` returns `client` for a move into a `CLIENT_LOCATION_PREFIX` ("Client:") location, and `harvest_sync` skips client harvests (never an Odoo receipt). Map style: the base-plan QGIS loader files home-farm layers in a home-farm group and splits `client` trees into their own symbol/group, off by default. Smoke asserts the update hooks ran. Train #5.
- AgriforestryOS: `scripts/new_client_project.py` — per-client QGIS project from the home-farm base plan (consult phase 2 E, GOL-3577). Clones `GoldberryGrove_BasePlan.qgz` to `<opportunity>.qgz` (slug of `<crm.lead id> <lead name>`, the same key as the Spaces export prefix `consult/<opportunity>/`), keeps every layer group, the CRS, print layouts and styling, and removes the home-farm layers from every place a project references them (layer tree, projectlayers, legacy legend, layer order, custom order, snapping, visibility presets, layout LayerSets) so the clone opens with no missing-layer prompts. Basemaps (XYZ/WMS/vector-tile) are kept; `--keep GLOB` keeps named home layers; `--list`/`--dry-run`/`--force`. Stdlib only, no QGIS needed; 8 tests on a synthetic project. Docs in `docs/workflows/new-client-project.md`; advisory `scripts-ci.yml`.
- AgriforestryOS: Tailscale HTTPS ingress + post-deploy verify — farmOS is published only on `127.0.0.1:80` and exposed on the tailnet over HTTPS via `tailscale serve` (real cert at `https://agriforestryos-<tier>.<tailnet>.ts.net`; needs MagicDNS+HTTPS enabled). `www`/`db` get container healthchecks, and both deploy workflows now **fail if farmOS isn't healthy** after `up -d --build`. Adds a pre-promotion review checklist to the preprod runbook.
- AgriforestryOS: release-pipeline rename — the auto-deploy remote tier is now **`preprod`** (was "dev"), and `docker-compose.prod.yml` is renamed **`docker-compose.server.yml`** (it defines the one server stack shared by both tiers). Workflows `deploy-preprod.yml`/`migrate-preprod.yml` use `PREPROD_*` secrets + `DEPLOY_PREPROD_ENABLED`; Terraform's default tier is `preprod` (prod stays a separate workspace). Also fixes a Sprint 7 bug: the deploy trigger now watches `backup-service/**`. Behavior-neutral; prod (tag-promoted, approval-gated) is unchanged.
- AgriforestryOS: prod tier + required-reviewer approval gate (Sprint 7, production-readiness blocker #4) — the "human approves → prod" step. New `deploy-prod.yml` (promote a `v*` tag / dispatched ref) and `migrate-prod.yml` (manual `drush updb`, snapshot-first) both run under the **`prod` GitHub Environment**, which pauses each run for a **required reviewer** before anything touches production. Prod is a separate, isolated tier: a Terraform **workspace** (`-var environment=prod`, separate state) with a **block-storage volume** (`backups_volume_size_gb`) mounted at `/opt/agriforestryos/backups` so local backups survive droplet replacement; the compose `backups` volume now binds to that path (works on dev disk too). Secrets are **environment-scoped** (`DEPLOY_PROD_HOST` / `DEPLOY_PROD_SSH_KEY` / `PROD_ENV_FILE`), armed by `DEPLOY_PROD_ENABLED`. The prod deploy validates its ref against shell-metacharacter injection before use. Full runbook: `docs/hosting/prod-deploy.md` (incl. the `gh api` to create the Environment + reviewer). dev unchanged.
- AgriforestryOS: private-mesh hardening (Sprint 7, production-readiness blocker #3) — the droplet joins a **Tailscale** tailnet on boot (cloud-init) and the DigitalOcean **cloud firewall** drops public `80`/`443`, leaving only `22/tcp` (SSH break-glass + CI deploy) and `41641/udp` (Tailscale). farmOS is now reachable **only over the tailnet**, where WireGuard encrypts all transit — so basic auth over http is acceptable and no public TLS certs / OAuth2 migration are needed. (The cloud firewall is the real control: Docker's published ports bypass `ufw`, but not the NIC-level cloud firewall.) New required Terraform input `tailscale_auth_key` (sensitive; via `TF_VAR_…`), a `farmos_url_note` output, and updated `infra/terraform/` README + `docs/hosting/dev-deploy.md` (operator access is now tailnet-based; the MCP server points `FARMOS_BASE_URL` at the MagicDNS name). Local dev and the CI deploy path (public `:22`) are unchanged.
- AgriforestryOS: production farmOS image (Sprint 7, production-readiness blocker #2) — `docker/farmos.Dockerfile` pins the farmOS base **by digest** (resolved from `farmos/farmos:4.x-dev`, not the moving tag) and **bakes the `farm_syntropic` module in** (no live bind-mount, `XDEBUG_MODE=off`). `docker-compose.prod.yml`'s `www` now builds this image (context = repo root) instead of mounting the dev image + module; `up -d --build` (what the deploy workflow runs) ships committed module changes, and the pinned digest is the one place farmOS advances in prod — bumped deliberately. Local dev is unchanged (`docker-compose.development.yml` keeps the bind-mount). New advisory `farmos-image-ci.yml` builds the image on Dockerfile/module changes to guard the pinned digest + COPY. (The deployed stack is now reproducible and self-contained — no moving tag, no bind-mount.)
- AgriforestryOS: `backup-service/` — database backup/restore (Sprint 7, production-readiness blocker #1). The farmOS DB is the irreplaceable system of record and had no backups; this adds daily `pg_dump -Fc` of both the farmOS DB and the PostGIS mirror, written **both** to a local volume and to **DigitalOcean Spaces**, with independent retention pruning (`BACKUP_KEEP` newest per database in each place; `0` = never prune). Degrades to **local-only with a warning** if `SPACES_*` creds are absent — never silently skips a backup; one DB's `pg_dump` failure never aborts the other. `restore.py` does manual `pg_restore --clean` from a local dump or `--from-s3`. Pure core (`dump_filename`, `prune_plan`, `s3_key`) + `BackupService` orchestration with `pg_dump`/filesystem/boto3 faked — 12 tests, no live Postgres/Spaces needed. Wired as the `backup` compose service (+ `backups` volume) with a per-package CI workflow; the manual **Run DB migrations** workflow now takes a `--reason premigrate` snapshot **before** `drush updb` (the rollback point for a bad update hook). Docs in `docs/hosting/backups.md`.
- AgriforestryOS: harvest → Odoo receipt sync (Sprint 6) — `sync-service/harvest_sync.py`, the reverse (farmOS → Odoo, event-driven) of the nursery sync. Reads new harvest logs, maps each harvested quantity to an Odoo **production `stock.move`** (virtual Production → stock, increasing on-hand qty of the matched product), stamping the farmOS log UUID as the move `origin` — which is also the idempotency key (Odoo is the dedup source of truth; re-runs never double-record). Product matched best-effort by name (quantity label → product); unmatched are skipped + logged, not guess-created. farmOS fraction-quantities normalized to numbers. Runs as a second service off the same sync-service image (`harvest-sync` in `compose.prod`, separate cursor + poll). 9 tests (pure flatten/map + orchestration with fakes). **Odoo modeling (production stock.move) is the reviewable assumption.**
- AgriforestryOS: dev deploy pipeline — `docker/docker-compose.prod.yml` (one server stack: farmOS + Postgres + PostGIS + sync-service + postgis-etl; config from `.env`, DB ports unpublished), `.github/workflows/deploy-dev.yml` (auto app-deploy on merge to `4.x` — SSH to the droplet, pull, `compose up --build`, `drush cr`; **never** runs migrations), and `.github/workflows/migrate-dev.yml` (manual `workflow_dispatch` for `drush updb` — the deliberate, human-triggered migration step). Both workflows are dormant until `vars.DEPLOY_ENABLED == 'true'`. Secrets flow 1Password → GitHub secrets → server `.env` at deploy time (never committed). Runbook in `docs/hosting/dev-deploy.md`. MCP server + QGIS stay operator-local (not deployed).
- AgriforestryOS: `infra/terraform/` — Terraform IaC for the **dev environment** on DigitalOcean. Provisions a Docker-host droplet (Ubuntu 24.04, 4GB default) with cloud-init (installs Docker, creates a `deploy` user, clones the repo, sets `ufw`), a **reserved IP** (stable deploy target across rebuilds), and a **firewall** that exposes only 22/80/443 — Postgres/PostGIS stay off the public internet. API token via `DIGITALOCEAN_TOKEN` env (never in code); state gitignored. This is the infrastructure half of the planned `code → CI → auto-deploy → dev` pipeline; GitHub Actions will deploy the app onto `terraform output reserved_ip`. `terraform validate` clean.
- AgriforestryOS: `list_harvests` + `harvest_summary` MCP tools (Sprint 6) — read the farmOS harvest log for yield tracking. `list_harvests` returns harvest records with harvested assets and quantities (value / units / measure / label, with farmOS fraction values normalized to numbers), filterable by asset and date range; `harvest_summary` aggregates quantities by `asset`, `month`, or `measure`. Pure flatten/aggregate logic in `harvest.py`, 10 tests over a representative JSON:API fixture — no live farmOS needed. Foundation for the Odoo harvest→receipt sync. MCP server now exposes 8 tools.
- AgriforestryOS: `spatial_query` MCP tool (Sprint 5) — sixth tool on the farmOS MCP server, running proximity queries against the PostGIS mirror. Finds assets of a type (`trees` / `infrastructure` / `plantings` / `land_areas`) near a WGS84 point, ordered nearest-first with a `distance_m` field; optional `within_m` radius (ST_DWithin, GiST-index-assisted) answers "trees within 30 m of the well", omitting it gives nearest-N. SQL builder is pure/allow-listed (no injection surface — table/columns never interpolated, all values bound); execution via psycopg. PostGIS is optional — the tool returns a clear error if `POSTGIS_DSN` is unset and the other five tools are unaffected. Ships `spatial.py` + 8 tests (pure builder + fake-psycopg runner).
- AgriforestryOS: `postgis-etl/` — farmOS → PostGIS spatial-mirror ETL (Sprint 5). Mirrors Tree / Infrastructure / Tree Planting / Land asset geometries into PostGIS so QGIS can draw live layers and the farmOS MCP server can run spatial SQL. Each pass fetches assets via JSON:API, flattens to rows (attributes + relationship names + `intrinsic_geometry` WKT), upserts keyed on asset UUID (reprojecting WGS84 → EPSG:26917 in-DB via `ST_Transform`), and prunes rows whose assets no longer exist upstream — idempotent, converges the mirror to match farmOS. Python 3.11+, uv, httpx + psycopg. Ships `schema.sql` (4 GiST-indexed tables), `farmos.py`, `extract.py`, `db.py`, `etl.py`, a `Dockerfile`, and 12 faked tests (no live farmOS/PostGIS needed).
- AgriforestryOS: `docker/docker-compose.postgis.yml` — compose override adding a `postgis/postgis:16-3.4` service (the spatial mirror, separate from farmOS's operational DB) on host port 5433, db `agriforestryos`. Schema auto-created by the ETL on first run.
- AgriforestryOS: `.github/workflows/postgis-etl-ci.yml` — advisory CI running the postgis-etl pytest suite on `postgis-etl/**` changes. Mirrors the other package CIs; pinned to `astral-sh/setup-uv@08807647` (v8.1.0).
- AgriforestryOS: `e2e_test.py` — Sprint 4 end-to-end pipeline acceptance test. Drives the real transform code across all five seams (Odoo transfer → mapping → farmOS asset shape → GeoJSON export → QGIS load script) and asserts the data contract at each stage. Runs simulated (no live services, CI-safe) by default; `--live` documents the runbook against a running Odoo + farmOS + sync stack. This test caught a real bug: `tenure` was missing from the GeoJSON export spec (see Fixed).
- AgriforestryOS: `sync-service/` — Odoo ↔ farmOS sync service (Sprint 4). Bidirectional, location-driven sync keyed on Odoo lot/serial: a stock move *into* the Orchard creates a farmOS Tree asset (species term resolved/auto-created, `tenure` set from product category, geometry left null until placed); a move *out of* the Orchard archives the matching Tree. Idempotent on `odoo_lot` with a JSON cursor high-water mark. Python 3.11+, uv, httpx; basic-auth to farmOS, XML-RPC to Odoo. 23 tests, fully faked/HTTP-mocked — no live Odoo or farmOS required. Ships `mapping.py`, `odoo_client.py`, `farmos_writer.py`, `state.py`, `sync.py`, and a `Dockerfile`.
- AgriforestryOS: `tenure` field on the Tree asset type (`list_string`: `permanent` | `nursery_stock`) — distinguishes permanent orchard plantings from temporary alley-crop nursery stock destined for sale. Set by the Odoo sync, carried into the GeoJSON export for distinct map styling, and drives the archive-on-sale lifecycle. Tree custom-field count goes 14 → 15; field-schema kernel test updated.
- AgriforestryOS: `mcp-server/export_geojson.py` — farmOS → GeoJSON export for QGIS (Sprint 4). Fetches Tree / Infrastructure / Tree Planting assets via JSON:API, converts each asset's `intrinsic_geometry` (WKT, WGS84) to GeoJSON, and flattens relationship indirection (species / stratum / health) into flat feature properties. Writes one FeatureCollection per type; skips geometry-less assets gracefully. Companion `load_qgis_layers.py` builds a styled, idempotent PyQGIS load script. 14 added tests.
- AgriforestryOS: `.github/workflows/sync-service-ci.yml` — advisory CI workflow running the sync-service pytest suite on every `sync-service/**` change. Mirrors `mcp-server-ci.yml`; pinned to `astral-sh/setup-uv@08807647` (v8.1.0).
- AgriforestryOS: `mcp-server/` — read-only FastMCP server exposing AgriforestryOS farm data to Claude via five curated JSON:API tools (`list_asset_types`, `count_trees`, `query_trees`, `get_tree`, `list_infrastructure`). Python 3.11+, uv, FastMCP 3.3.x. All 12 tests are fully mocked via pytest-httpx — no live farmOS required.
- AgriforestryOS: `.github/workflows/mcp-server-ci.yml` — advisory CI workflow running the MCP server pytest suite on every `mcp-server/**` change. Pinned to `astral-sh/setup-uv@08807647` (v8.1.0).
- AgriforestryOS: `tree_planting` asset bundle — records a row or block of same-species trees with species, variety, tree count (min 1), spacing, planting date, source, notes, and geometry fields. Shipped via `TreePlanting.php` plugin and `asset.type.tree_planting.yml` config entity.
- AgriforestryOS: `parent_planting` entity-reference field on the Tree asset type — typed to accept only `tree_planting` assets (via `FarmFieldFactory` `target_bundle` shorthand for `target_type: asset`). Tree custom-field count goes 13 → 14.
- AgriforestryOS: Drupal View `tree_planting_trees` — lists Tree assets linked to a given Tree Planting via `parent_planting`. Shipped in `config/install/views.view.tree_planting_trees.yml`. The `page_embed` display is available for manual block placement (Structure → Block Layout); not auto-placed on the Planting page in v1.
- AgriforestryOS: 4 new kernel test methods in `FarmSyntropicFieldSchemaTest` — `testTreePlantingBundleRegistered`, `testTreePlantingFieldsRegistered`, `testTreeParentPlantingFieldRegistered`, and `testTreePlantingTreeCountValidation`. Class now has 12 test methods, all green.
- AgriforestryOS: 3 implementation plans for upcoming Phase 2 work [#6](https://github.com/Goldberry-Playground/AgriforestryOS/pull/6) — capacity-field split, Tree Planting asset type, and farmOS MCP server v1.
- AgriforestryOS: docker-compose override (`docker/docker-compose.farm-syntropic.yml`) that bind-mounts the repo-root `modules/farm_syntropic/` directory into the running farmOS container for a live dev loop.
- AgriforestryOS: kernel test (`FarmSyntropicFieldSchemaTest`) that asserts asset bundles register, all custom fields exist on each bundle, taxonomies install, and decimal range constraints actually reject out-of-range values.
- AgriforestryOS: PHPStan CI workflow scoped to `modules/farm_syntropic` at level 5 (replaces the removed CodeQL workflow — CodeQL does not support PHP).
- AgriforestryOS: Infrastructure asset type gains two structured capacity fields: `capacity_value` (decimal, precision 10 scale 3, min 0) and `capacity_unit` (list_string with 10 controlled units covering solar, irrigation, electrical, and fencing). Values are queryable via JSON:API and Drupal Views.
- AgriforestryOS: `farm_syntropic.install` with `farm_syntropic_update_8001()` — logs any existing Infrastructure `capacity` strings at WARNING level before dropping the old field, then installs the two new bundle fields via `installFieldStorageDefinition()` (Drupal 11–compatible — `applyUpdates()` was removed).

### Changed

- AgriforestryOS: `docs/workflows/tree-inventory-data-entry.md` — added "When to use Tree Planting first" section as the recommended path for rows and blocks; demoted the per-tree workflow to a secondary path used only when individual tracking matters (dead trees, grafts, sensor-mounted specimens).
- AgriforestryOS: smoke test workflow extended — `tree_planting` added to bundle verification; new steps validate planting creation, Tree↔Planting bidirectional link, bundle-constraint enforcement (parent_planting rejects non-tree_planting targets), and JSON:API exposure of the new bundle.
- AgriforestryOS: Extracted `Infrastructure::capacityFieldOptions()` static method — eliminates duplication of the capacity field definitions between `Infrastructure.php` and `farm_syntropic.install`. Added `testCapacityUnitAllowedValues` kernel test guarding against list truncation.
- AgriforestryOS: Tree asset type `dbh_cm`, `height_m`, and `canopy_radius_m` now have min/max range constraints (0–1000 cm, 0–200 m, 0–100 m respectively) that gate both the form widget and JSON:API writes via Drupal entity validation.
- AgriforestryOS: **JSON:API breaking change** — the `capacity` attribute is removed from the `/jsonapi/asset/infrastructure` endpoint and replaced by `capacity_value` and `capacity_unit`. The field carried a `TODO(phase-2)` comment since its initial commit and has no confirmed external consumers. Run `drush updb` after deploying to apply `farm_syntropic_update_8001()`.

### Fixed

- AgriforestryOS: `farm_syntropic_update_8002` — installs field storage for `tenure` and `parent_planting` on **existing** sites. Both fields were added to the Tree asset type in code (tree-planting + Odoo-sync work) without an update hook, so fresh installs worked (and CI's fresh-stack smoke test passed) but existing installs broke on every Tree read — UI, JSON:API, and the PostGIS ETL — with `Undefined table: asset__tenure` / `asset__parent_planting`. Surfaced by bringing up the dev stack against the existing Sprint-3.5 database. The hook guards on table existence, so it's a no-op on fresh installs and re-runs; validated against live Drupal 11.
- AgriforestryOS: `postgis-etl` now skips an asset type that returns 404 (not installed on this farmOS, e.g. `land`) instead of aborting the whole mirror pass. `FarmOSReadError` carries a `status_code`; the ETL treats 404 as "absent, skip" and re-raises everything else. +2 tests.
- AgriforestryOS: `tenure` was not carried into the GeoJSON export — added it to the Tree export spec so nursery-stock trees can be styled distinctly on the QGIS placement map. Caught by the new `e2e_test.py` pipeline test; guarded by a unit regression test. Also made `export_geojson.py`'s `FarmOSClient` import lazy so the pure transform functions are reusable without installing `fastmcp`.
- AgriforestryOS: restored `docker/docker-compose.development.yml`, removed in error by PR #11's upstream-source strip. It is the local dev / live-E2E harness (farmOS + Postgres, bind-mounting `./www`), now fork-maintained. Without it the development stack and the sync-service / export `--live` paths could not be brought up.
- [Fork-scope CI linters and remove CodeQL workflow #3](https://github.com/Goldberry-Playground/AgriforestryOS/pull/3) (AgriforestryOS fork) — fixes CI runs that were failing on inherited upstream paths since the Sprint 3.5 foundation merge.
- [Fix dashboard block title access #1075](https://github.com/farmOS/farmOS/pull/1075)

## [4.0.1] 2026-04-16

### Security

- Updated Drupal core to 11.3.7 for
  [SA-CORE-2026-001](https://www.drupal.org/sa-core-2026-001), and
  [SA-CORE-2026-002](https://www.drupal.org/sa-core-2026-002).

## [4.0.0] 2026-03-20

This is the first "stable" release of farmOS v4.

Read the [Community blog post](https://farmOS.org/blog/2026/farmOS-v4-and-v3.5/)
for a summary of notable changes.

If you are updating from farmOS v3, please refer to the release notes for
breaking changes in [4.0.0-beta1], [4.0.0-beta2], [4.0.0-beta3], and
[4.0.0-beta4] below.

### Changed

- [Validate that logs only reference assets in the same farm #1070](https://github.com/farmOS/farmOS/pull/1070)

### Fixed

- [Fix ContentEntityGeometryNormalizer support check #1064](https://github.com/farmOS/farmOS/pull/1064)

## [4.0.0-beta4] 2026-03-09

### Fixed

- [Fix Fatal error: Trait FarmFormProtectionTrait not found during update from 3.x #1063](https://github.com/farmOS/farmOS/pull/1063)
- [Allow importing taxonomy term CSVs without parent column #1054](https://github.com/farmOS/farmOS/pull/1054)
- [Fix exposed taxonomy term reference filters in Views #1060](https://github.com/farmOS/farmOS/pull/1060)
- [Fix asset parent/child farm validation when neither asset is in a farm #1061](https://github.com/farmOS/farmOS/pull/1061)

### Changed

- [Move "Add log" action and asset field population logic to farm_log_asset module #1053](https://github.com/farmOS/farmOS/pull/1053)
- Update PostgreSQL to 17 in Docker Compose configurations.

## [4.0.0-beta3] 2026-02-21

### Added

- AgriforestryOS fork: 3 implementation plans for upcoming Phase 2 work [#6](https://github.com/Goldberry-Playground/AgriforestryOS/pull/6) — capacity-field split, Tree Planting asset type, and farmOS MCP server v1.
- [Document browser version support #1047](https://github.com/farmOS/farmOS/pull/1047)

### Changed

- [Change comment form "Save" button to "Save comment" #1046](https://github.com/farmOS/farmOS/pull/1046)

### Fixed

- [Fix missing action links on entity collection pages #1050](https://github.com/farmOS/farmOS/pull/1050)
- [Fix asset and plan update hooks for prefixed database tables #1051](https://github.com/farmOS/farmOS/pull/1051)
- [Validate entity bundle in asset/log/etc page_type display logic #1048](https://github.com/farmOS/farmOS/pull/1048)
- [Clear access_policy cache when modules are installed #1049](https://github.com/farmOS/farmOS/pull/1049)

## [4.0.0-beta2] 2026-02-12

### Changed

- Update `drupal/simple_oauth` patch for [Issue #3573262: Calculated permissions have a cache max age of 0](https://www.drupal.org/project/simple_oauth/issues/3573262) [#1044](https://github.com/farmOS/farmOS/pull/1044)

## [4.0.0-beta1] 2026-02-11

This is the first release of the farmOS 4.x branch, following
[semantic versioning](https://semver.org/). This means changes have been made
which may be incompatible with existing integrations. These "breaking" changes
are described below, with links to specific issues/pull requests for more
details.

Update to the latest farmOS 3.x release before attempting to update to farmOS
4.x. All the automated database and configuration updates for the farmOS 2.x and
3.x branches have been removed. Updating to the latest release on the 3.x branch
will ensure that all necessary changes have been applied before updating to 4.x.

Please note that pre-built "packaged" releases of farmOS are no longer one of
the recommended methods for hosting farmOS. They will still be generated with
each release, but system administrators are encouraged to move to a deployment
workflow that uses Docker and/or Composer. See the updated farmOS installation
guide for more information.

farmOS v4 updates Drupal to version 11. If you have built any add-on modules for
farmOS, you will need to check that they are compatible with Drupal 11, and
declare support in your `*.info.yml` file by changing `core_version_requirement`
from `^10` to `^10 || ^11` (to indicate that it works on both versions), or just
`^11` (to indicate that it only works on Drupal 11). The PHPStan tool that is
included with the farmOS `4.x-dev` Docker image can be used to perform static
analysis of your module code to see if there are deprecations that need to be
fixed. See
[farmOS coding standards](https://farmos.org/development/environment/code/) for
more information.

farmOS v4 requires PHP 8.4, and has the following minimum database version
requirements (inherited from
[Drupal 11](https://www.drupal.org/docs/getting-started/system-requirements/database-server-requirements)):

- PostgreSQL 16+
- MariaDB 10.6+
- MySQL/Percona 8.0+
- SQLite 3.45+

### Added

- AgriforestryOS fork: 3 implementation plans for upcoming Phase 2 work [#6](https://github.com/Goldberry-Playground/AgriforestryOS/pull/6) — capacity-field split, Tree Planting asset type, and farmOS MCP server v1.
- [Add a farmOS setup wizard #1035](https://github.com/farmOS/farmOS/pull/1035)
- [Add an Organization entity type with a Farm bundle #849](https://github.com/farmOS/farmOS/pull/849)
- [Add Google Maps base layers #946](https://github.com/farmOS/farmOS/pull/946)
- [Allow API access to organizations #1010](https://github.com/farmOS/farmOS/pull/1010)
- [Issue #3304608: Add an "abandoned" log status](https://www.drupal.org/project/farm/issues/3304608)
- [Add default plan status options: "planning", "done", "abandoned" #986](https://github.com/farmOS/farmOS/pull/986)
- [Add Term Merge module #961](https://github.com/farmOS/farmOS/pull/961)
- [Add a Config Admin role for granting access to farmOS configuration #1022](https://github.com/farmOS/farmOS/pull/1022)
- [Add support for attributes in farmOS plugin types #963](https://github.com/farmOS/farmOS/pull/963)
- [Set asset/log flags via CSV importers #955](https://github.com/farmOS/farmOS/pull/955)
- [Add a hook for excluding fields from CSV importers #958](https://github.com/farmOS/farmOS/pull/958)
- [Include config fields in CSV importers #959](https://github.com/farmOS/farmOS/pull/959)
- Add support for decimal and integer fields in CSV importers.
- [Add map layer for "Other Location" assets #966](https://github.com/farmOS/farmOS/pull/966)
- [Add ability to assign plan ownership #1015](https://github.com/farmOS/farmOS/pull/1015)
- [Show violation messages when validation fails in bulk action forms #1018](https://github.com/farmOS/farmOS/pull/1018)
- [Add warning when navigating away from forms with unsaved changes #1025](https://github.com/farmOS/farmOS/pull/1025)
- [Document how to use symfony/mailer for email SMTP relay #844](https://github.com/farmOS/farmOS/pull/844)
- [Document setup of local Git repositories #1032](https://github.com/farmOS/farmOS/pull/1032)

### Changed

- [farmOS 4.x requires PHP 8.4 #979](https://github.com/farmOS/farmOS/pull/979)
- [Issue #3488916: Update Drupal core to 11.x](https://www.drupal.org/project/farm/issues/3488916)
- [Update farmOS-map to v3.0.0 #1038](https://github.com/farmOS/farmOS/pull/1038)
- [Run Docker container as www-data user #1009](https://github.com/farmOS/farmOS/pull/1009)
- [Declare PHP extensions as required: bcmath, exif, geos #1013](https://github.com/farmOS/farmOS/pull/1013)
- [Update Drupal to v11.2, PHPUnit to v11, PHPStan to v2 #980](https://github.com/farmOS/farmOS/pull/980)
- [Update Docker base image to Debian Trixie #992](https://github.com/farmOS/farmOS/pull/992)
- [Change how assets and plans are archived #986](https://github.com/farmOS/farmOS/pull/986)
- [Change Animal asset is_castrated attribute to is_sterile #960](https://github.com/farmOS/farmOS/pull/960)
- [Convert equipment to a base field #956](https://github.com/farmOS/farmOS/pull/956)
- [Convert quick to a base field #957](https://github.com/farmOS/farmOS/pull/957)
- [Make farmOS API OAuth2 Server optional #973](https://github.com/farmOS/farmOS/pull/973)
- [Make the farmOS API optional #974](https://github.com/farmOS/farmOS/pull/974)
- [Move QuantityCsvNormalizer to farm_csv module #977](https://github.com/farmOS/farmOS/pull/977)
- [The farm_account_admin role has moved to a new farm_account_admin module](https://www.drupal.org/node/3527786)
- [The farm_manager, farm_worker, and farm_viewer roles have moved to their own modules](https://www.drupal.org/node/3527787)
- [Allow plans without active status in farm_plan View #978](https://github.com/farmOS/farmOS/pull/978)
- [Rename primary tab in edit forms to General #985](https://github.com/farmOS/farmOS/pull/985)
- [Inject entity_type.manager and current_user service dependencies into QuickFormBase class #989](https://github.com/farmOS/farmOS/pull/989)
- [Allow the "type" base field view display to be configured #990](https://github.com/farmOS/farmOS/pull/990)
- [Title improvements to entity forms, buttons, and Views #996](https://github.com/farmOS/farmOS/pull/996)
- [Use PHP 8 constructor property promotion #1005](https://github.com/farmOS/farmOS/pull/1005)
- [Autowire injected service dependencies #1006](https://github.com/farmOS/farmOS/pull/1006)
- [Autowire classes that extend from PluginBase #1008](https://github.com/farmOS/farmOS/pull/1008)
- [Convert all procedural hook implementations to Hook classes #1007](https://github.com/farmOS/farmOS/pull/1007)
- [Implement ManagedRolePermissions access policy and simple_oauth scope granularity #922](https://github.com/farmOS/farmOS/pull/922)
- [Change farmOS Update config revert logic from opt-out to opt-in #1011](https://github.com/farmOS/farmOS/pull/1011)
- [Issue #3413263: Use Entity API query access handler to filter entity queries based on user permissions](https://www.drupal.org/project/farm/issues/3413263)
- [Allow more granular access to views #965](https://github.com/farmOS/farmOS/pull/965)
- [Do not set blank revision log messages #1029](https://github.com/farmOS/farmOS/pull/1029)
- [Sort user selection alphabetically by name #1026](https://github.com/farmOS/farmOS/pull/1026)
- [Sort "Active plans" by last updated #1027](https://github.com/farmOS/farmOS/pull/1027)
- [Do not use birth log label in child revision log message #1019](https://github.com/farmOS/farmOS/pull/1019)
- [Soften farm_field module dependencies #1020](https://github.com/farmOS/farmOS/pull/1020)
- [Workers can only delete their own records #1033](https://github.com/farmOS/farmOS/pull/1033)
- [Workers cannot update or delete taxonomy terms #1033](https://github.com/farmOS/farmOS/pull/1033)
- [Allow birth quick form to create up to 20 children #1030](https://github.com/farmOS/farmOS/pull/1030)
- [Always consider revision translations affected #1041](https://github.com/farmOS/farmOS/pull/1041)
- [Update drupal/simple_oauth to ^6.1 #1028](https://github.com/farmOS/farmOS/pull/1028)

### Deprecated

- [farmOS core plugin type annotations are deprecated](https://www.drupal.org/node/3523485)
- [Asset entity last_archived base field is deprecated](https://www.drupal.org/node/3539444)

### Removed

- [Remove asset status field #986](https://github.com/farmOS/farmOS/pull/986)
- [Move Field Kit module to contrib #1037](https://github.com/farmOS/farmOS/pull/1037)
- [Remove 2.x and 3.x update hooks #962](https://github.com/farmOS/farmOS/pull/962)
- Remove [deprecated Drupal 7 asset migration source plugin](https://www.drupal.org/node/3410747)
- Remove [deprecated Drupal 7 plan migration source plugin](https://www.drupal.org/node/3498065)
- Remove [deprecated data stream migration plugins](https://www.drupal.org/node/3498069)
- Remove [EXIF Orientation](https://www.drupal.org/project/exif_orientation) module (see [Automatically rotate derivative images based on EXIF Orientation #941](https://github.com/farmOS/farmOS/pull/941))
- Remove [JSON:API Extras](https://www.drupal.org/project/jsonapi_extras) module (see [Remove dependency on JSON:API Extras module #964](https://github.com/farmOS/farmOS/pull/964))
- Remove [Migrate Source UI](https://www.drupal.org/project/migrate_source_ui) module (see [Remove dependency on Migrate Source UI module #994](https://github.com/farmOS/farmOS/pull/994))
- [Do not generate keys during farm_api_install() #972](https://github.com/farmOS/farmOS/pull/972)
- [Remove asset_admin and plan_admin Views #1012](https://github.com/farmOS/farmOS/pull/1012)
- Remove `farm_settings` module (see [The farm_settings module has been merged into farm_setup](https://www.drupal.org/node/3559903))
- [Remove farm_install_modules() installation task #1034](https://github.com/farmOS/farmOS/pull/1034)

### Fixed

- [Fix plan_record bundle field providers #969](https://github.com/farmOS/farmOS/pull/969)
- [Fix logic for forcing entity revision creation #988](https://github.com/farmOS/farmOS/pull/969)
- [Fix CSV importer compatibility with migrate_source_ui v1.3+ #993](https://github.com/farmOS/farmOS/pull/993)
- [Check that real path exists before loading exif data #1000](https://github.com/farmOS/farmOS/pull/1000)
- [Do not allow entity revisions to be reverted #1004](https://github.com/farmOS/farmOS/pull/1004)
- [Fix dashboard block access checking #1031](https://github.com/farmOS/farmOS/pull/1031)
- [Fix page for adding quick form instances #1017](https://github.com/farmOS/farmOS/pull/1017)
- [Fix errors during update from 3.x #1042](https://github.com/farmOS/farmOS/pull/1042)

## farmOS 3.x

farmOS 3.x release notes are available in the 3.x branch's
[CHANGELOG.md](https://github.com/farmOS/farmOS/blob/3.x/CHANGELOG.md)

## farmOS 2.x

farmOS 2.x release notes are available in the 2.x branch's
[CHANGELOG.md](https://github.com/farmOS/farmOS/blob/2.x/CHANGELOG.md)

## farmOS 1.x

farmOS 1.x release notes are available in the
[farmOS releases on Drupal.org](https://www.drupal.org/project/farm/releases?version=7.x-1).

[Unreleased]: https://github.com/farmOS/farmOS/compare/4.0.1...4.x
[4.0.1]: https://github.com/farmOS/farmOS/releases/tag/4.0.1
[4.0.0]: https://github.com/farmOS/farmOS/releases/tag/4.0.0
[4.0.0-beta4]: https://github.com/farmOS/farmOS/releases/tag/4.0.0-beta4
[4.0.0-beta3]: https://github.com/farmOS/farmOS/releases/tag/4.0.0-beta3
[4.0.0-beta2]: https://github.com/farmOS/farmOS/releases/tag/4.0.0-beta2
[4.0.0-beta1]: https://github.com/farmOS/farmOS/releases/tag/4.0.0-beta1
