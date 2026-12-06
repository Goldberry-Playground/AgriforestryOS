# AgriforestryOS — notes for Claude and agents

The Goldberry Grove land-design platform: farmOS module + image, Python services, the Grove Consult dashboard and the lab prototypes. Start with `README.md` for what each part does.

## Branches and history

- **Default branch is `main`.** `4.x` is archived (old fork history, tag `archive/farmos-fork`). Never branch from it or target it.
- This is not a farmOS fork. Always `gh pr create --repo Goldberry-Playground/AgriforestryOS` so nothing leaks to `farmOS/farmOS`.

## Layout

| Path | What | Owner (`ownership.yml`) |
|---|---|---|
| `modules/farm_syntropic/` | farmOS module (PHP) | engineering-ada |
| `docker/` | farmOS image + compose | devops-terra |
| `mcp-server/`, `sync-service/`, `postgis-etl/`, `backup-service/` | Python services (uv, pytest) | engineering-ada (`backup-service`: devops-terra) |
| `scripts/` | `new_client_project.py`, CI helpers | engineering-ada |
| `apps/consult/` | Grove Consult dashboard (Next.js, standalone pnpm) | frontend-iris |
| `labs/` | static prototypes → CF Pages `grove-lab` | frontend-iris |
| `infra/terraform/` | farmOS droplet tier | devops-terra |

Lives elsewhere: the retail planner (`/plan`, `packages/planner`) is in grove-sites; consult Odoo models and the planner facts feed are in grove-odoo-modules; the consult host (`consult.tf`, `consult_image_tag`) is in odoocker; its Cloudflare Access app is in AgenticOS.

## Merging and the train

- PRs go through the merge queue on `main` (squash). Every PR needs a `CHANGELOG.md` entry under `[Unreleased]` (`enforce-changelog.yml`).
- Agent PRs need the `agent-review/*` sign-off; `auto-approve.yml` then enqueues them. Protected paths are held for Josh.
- Production follows the Grove release train: freeze Friday EOD ET, QA Monday, promote Wednesday, teardown Thursday. Anything unmerged at freeze rides the next train.
- farmOS services auto-deploy to preprod on merge to `main`; DB migrations (`drush updb`) and prod are manual workflows (`docs/hosting/`). The consult image is promoted through odoocker's `consult_image_tag`. As of 2026-12-03 both are dormant: `DEPLOY_PREPROD_ENABLED` is unset (the preprod deploy skips; per Josh's 2026-12-04 ruling the existing tailnet-only preprod host is the farmOS instance for now, with no DigitalOcean droplet) and odoocker's `consult_enabled` is `false` (no consult app on prod).

## Rules

- No secrets in the repo. `.env.example` files only; real values come from 1Password / GitHub secrets.
- Run the narrowest check that proves a change: `uv run --project <service> pytest`, or in `apps/consult` `pnpm lint && pnpm type-check && pnpm test`.
