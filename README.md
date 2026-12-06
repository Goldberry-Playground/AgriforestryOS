# AgriforestryOS

The land-design platform behind Goldberry Grove and Grove Consult. One repo holds the farmOS module and image, the MCP server, the Odoo sync, the PostGIS ETL, the QGIS client-project script, the Grove Consult staff dashboard and the lab prototypes. It is built for syntropic agroforestry: trees, shrubs and ground covers planted together in successional layers, managed over decades, and tracked by stratum, guild and succession stage rather than by crop and harvest date.

[![Licence](https://img.shields.io/badge/Licence-GPL%202.0-blue.svg)](https://opensource.org/licenses/GPL-2.0/)
[![farmOS](https://img.shields.io/badge/runs%20on-farmOS%204.x-green)](https://farmOS.org)

---

## How the stack divides the work

Each system owns one kind of fact. Nothing is stored twice.

| System | Owns | In this repo |
|---|---|---|
| **farmOS** | The ground record: what is planted where, assets, geometry, activity logs | `modules/farm_syntropic`, `docker/` (stock farmOS image + our module) |
| **Odoo** | The customer and the money: clients, quotes, orders, nursery stock, lots | Nothing. Odoo is read and written through `sync-service/` |
| **PostGIS + QGIS** | The map: a PostGIS mirror rebuilt from farmOS, drawn in QGIS | `postgis-etl/`, `scripts/new_client_project.py` |
| **MCP (Claude)** | The interface: asking questions of the record in plain language | `mcp-server/` |

The Grove Consult dashboard (`apps/consult`) holds no facts of its own. It reads the consult records from Odoo through the `grove_headless` API. This split comes from the consult dashboard spec (grove-odoo-modules#378).

---

## Repository layout

Default branch: `main`.

```
AgriforestryOS/
├── modules/farm_syntropic/   farmOS module: Tree, Infrastructure, Tree Planting + syntropic taxonomies
├── docker/                   farmOS image + compose files (dev, server, farm_syntropic overlay)
├── mcp-server/               farmOS MCP server (FastMCP, read-only tools)
├── sync-service/             Odoo ↔ farmOS sync (nursery transfers → Tree assets, harvest receipts)
├── postgis-etl/              farmOS → PostGIS mirror
├── backup-service/           Postgres backups to the droplet + DO Spaces
├── scripts/new_client_project.py   per-client QGIS project from the home-farm base plan
├── apps/consult/             Grove Consult staff dashboard (Next.js, consult.gatheringatthegrove.com)
├── labs/                     static prototypes → Cloudflare Pages grove-lab (lab.atthegrovenursery.com)
├── infra/terraform/          farmOS droplet tier (preprod / prod)
└── docs/                     hosting runbooks, workflows, specs and plans
```

### What lives in other repos

| Piece | Repo |
|---|---|
| Retail planner (`atthegrovenursery.com/plan`) and the `@grove/planner` engine (`packages/planner`) | grove-sites |
| Consult Odoo models, seed data and the planner facts feed (`grove_headless`) | grove-odoo-modules |
| Consult host infrastructure (`consult.tf`, `consult_image_tag`, promote input) | odoocker |
| Cloudflare Access for the consult host (`cloudflare-access-consult.tf`) | AgenticOS |

The retail planner and the consult dashboard share data, not code: both read the Odoo planner facts feed.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Claude (AI)                          │
│                                                             │
│  farmOS MCP server ◄──────────────────► QGIS MCP plugin    │
│  (query trees, infra,                   (load layers,       │
│   asset types)                           style, render map) │
└──────────┬──────────────────────────────────────┬──────────┘
           │                                      │
           ▼                                      ▼
┌──────────────────────┐   postgis-etl  ┌─────────────────────┐
│   farmOS (Drupal)    │ ─────────────► │  PostGIS + QGIS     │
│  farm_syntropic      │                │  per-client .qgz    │
│  JSON:API            │                │                     │
└──────────┬───────────┘                └─────────────────────┘
           │ sync-service
           ▼
┌──────────────────────┐                ┌─────────────────────┐
│  Odoo ERP            │ ◄───────────── │  Grove Consult      │
│  (clients, stock,    │  grove_headless│  apps/consult       │
│   lots, orders)      │                │  (staff, behind CF  │
└──────────────────────┘                │   Access)           │
                                        └─────────────────────┘
```

**Layer responsibilities:**

| Layer | Tool | Role |
|---|---|---|
| Farm management | farmOS (Drupal) | Asset records, GPS geometry, activity logs, JSON:API |
| Geospatial | QGIS + PostGIS | Map rendering, spatial queries, placement planning |
| AI interface | Claude + MCP servers | Conversational queries, map generation, data entry |
| ERP | Odoo 19 | Clients, nursery inventory, purchase orders, sales, traceability |
| Consult dashboard | Next.js (`apps/consult`) | Staff pipeline, client intake, site and design tabs |

---

## What's Shipped

### `modules/farm_syntropic` — Drupal module

Custom farmOS module providing syntropic-specific asset types and taxonomies.

**Asset types:**

| Type | Geometry | Key fields |
|---|---|---|
| **Tree** | Point (trunk GPS) | species, variety, DBH (cm), height (m), canopy radius (m), stratum, succession stage, health status, planting date, source, Odoo lot/serial |
| **Infrastructure** | Point / LineString / Polygon | infrastructure type, material, capacity, installation date, condition, specifications |
| **Tree Planting** | LineString / Polygon | planting type, tree count, spacing (m), succession stage, design notes |

**Taxonomies:**

| Vocabulary | Terms |
|---|---|
| Syntropic Stratum | Emergent, High Canopy, Low Canopy, Shrub, Herbaceous, Ground Cover, Root/Tuber |
| Succession Stage | Placenta, Accumulation 1, Accumulation 2, Abundance |
| Infrastructure Type | Solar Panel, Solar Array, Irrigation Main Line, Irrigation Lateral, Drip Line, Fence Perimeter, Fence Interior, Gate, Valve, Well/Pump, Building/Barn, Compost Site, Water Tank/Cistern |
| Tree Health | Excellent, Good, Fair, Poor, Dead, Removed |

---

### `mcp-server/` — farmOS MCP server

A [FastMCP](https://github.com/jlowin/fastmcp) server that wraps the farmOS JSON:API (plus the PostGIS mirror) and exposes eight read-only tools to Claude.

**Tools:**

| Tool | Description |
|---|---|
| `list_asset_types` | List all registered asset bundle types in this farmOS instance |
| `count_trees` | Count Tree assets matching optional filters (species, stratum, planting year) |
| `query_trees` | Return a list of Tree assets with optional filters and configurable sparse fieldset |
| `get_tree` | Fetch a single Tree asset by UUID |
| `list_infrastructure` | List Infrastructure assets filtered by condition or type |
| `spatial_query` | Radius / nearest-N search against the PostGIS mirror (needs `POSTGIS_DSN`) |
| `list_harvests` | List harvest logs with their assets and quantities |
| `harvest_summary` | Aggregate harvest quantities by asset, month, or measure |

See [`mcp-server/README.md`](mcp-server/README.md) for full tool reference, auth setup, and example sessions.

Write tools (`create_tree`, `update_tree`, `archive_tree`) are planned for v1.1.

---

### QGIS Integration

Claude controls QGIS directly via the [jjsantos01/qgis_mcp](https://github.com/jjsantos01/qgis_mcp) plugin. This enables conversational map generation, layer management, and spatial analysis without leaving a Claude session.

**What this unlocks:**
- Load any vector or raster layer into QGIS from a Claude prompt
- Apply categorized/graduated symbology programmatically
- Render map images and export print layouts
- Execute arbitrary PyQGIS code for complex spatial operations
- Connect QGIS to PostGIS for live data layers (Sprint 5)

**Available MCP tools (once plugin is running):**

| Tool | Description |
|---|---|
| `ping` | Check QGIS MCP server connectivity |
| `get_qgis_info` | QGIS version and plugin state |
| `get_project_info` | Current project CRS, extent, layer count |
| `get_layers` | List all layers in the current project |
| `add_vector_layer` | Load a vector layer (shapefile, GeoJSON, KML, PostGIS) |
| `add_raster_layer` | Load a raster layer (GeoTIFF, etc.) |
| `execute_code` | Execute PyQGIS code — symbology, analysis, layout creation |
| `render_map` | Render the current map view to PNG at specified dimensions |
| `zoom_to_layer` | Zoom canvas to a layer's extent |
| `save_project` | Save the current project to `.qgz` |

#### Installing the QGIS MCP plugin

```bash
# Clone the plugin
git clone https://github.com/jjsantos01/qgis_mcp.git

# Copy the plugin folder into your QGIS plugins directory
# macOS
cp -r qgis_mcp/qgis_mcp_plugin ~/Library/Application\ Support/QGIS/QGIS3/profiles/default/python/plugins/

# Linux
cp -r qgis_mcp/qgis_mcp_plugin ~/.local/share/QGIS/QGIS3/profiles/default/python/plugins/
```

Then in QGIS: **Plugins → Manage and Install Plugins → Installed → QGIS MCP → Enable**.
Start the server: **Plugins → QGIS MCP → Start Server** (default port 9876).

#### Configuring Claude Code

Add to your `~/.claude/settings.json` under `mcpServers`:

```json
{
  "mcpServers": {
    "qgis": {
      "command": "uvx",
      "args": ["mcp-proxy", "http://localhost:9876/sse"]
    }
  }
}
```

Or using the Claude Code CLI:

```bash
claude mcp add qgis -- uvx mcp-proxy http://localhost:9876/sse
```

#### The Goldberry Grove base plan

`GoldberryGrove_BasePlan.qgz` (saved in `Permaculture Plans/Layouts/`) is the working QGIS project for Goldberry Grove. It contains:

| Layer group | Layers |
|---|---|
| Terrain | ClippedDEM.tif (NAD83 UTM Zone 17N), Contours 10ft |
| Property | ParcelLines (property boundary), Land Use (Forest / Field / WhiteSpace) |
| Water | Ponds, Pond Border, Pond Inflow North, Pond Inflow East |
| Structures | Buildings (categorized: Building / Greenhouse / Deck), Fence |
| Utilities | Utility Lines (overhead), Utility Points (power poles) |
| Access | Access Routes (categorized: Paved / Gravel / Unpaved / Walking) |
| Planning | Keyline (2 valid segments), Windbreaks (North / South / Riparian) |
| Planting grids | Front Fields, Back East Field, Back West Field, South Front Field, Garden, Garden Points |
| Trees | Existing Trees (canopy polygons), East Property Line |
| Soils | Soil Boundaries |

**Known data issues (documented):**
- Soil type attribute names are blank in the DBF — attribute join from the 2024 soil survey PDF is pending
- Keyline Feature 3 had a corrupt vertex (UTM coordinates stored in WGS84 layer) — filtered out via `setSubsetString('"fid" != 3')`
- DunbarRidges.shp and DunbarValleys.shp are valid WGS84 data but show `W=0 H=0` in `.extent()` queries due to small degree values — they render correctly with OTF reprojection enabled

---

### `apps/consult/` — Grove Consult dashboard

The staff dashboard for consulting work, at `consult.gatheringatthegrove.com` behind Cloudflare Access. A standalone pnpm Next.js project (no workspace): a **Pipeline** of consult leads by stage, and a **client workspace** with Intake, Site and Design tabs. It talks only to Odoo, through the `grove_headless` consult routes, and keeps the API key on the server.

CI: `consult-ci.yml` (lint, type-check, vitest, Playwright flow). Image: `consult-image.yml` pushes `ghcr.io/goldberry-playground/grove-consult:<sha>` on `main`; production will run the tag pinned by odoocker `consult_image_tag`. As of 2026-12-03 the host is not live: odoocker's `consult_enabled` gate is still `false`, so there is no `grove-consult-prod` app and no DNS record for the hostname. See [`apps/consult/README.md`](apps/consult/README.md).

---

### `labs/` — prototypes

Static, self-contained HTML prototypes (Planner Workshop sheet, Grove Planner Lab, Grove Consult Flow) served at `lab.atthegrovenursery.com` from Cloudflare Pages project `grove-lab`. `labs-deploy.yml` deploys on pushes to `main` that touch `labs/**`. Nothing in the shipped products imports them. See [`labs/README.md`](labs/README.md).

---

## Getting Started

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose
- [QGIS 3.x](https://qgis.org/download/) (for geospatial work)
- [uv](https://docs.astral.sh/uv/) (for the MCP server)
- [Claude Code](https://claude.ai/code) with MCP support

### 1. Deploy the farmOS Docker stack

```bash
git clone https://github.com/Goldberry-Playground/AgriforestryOS.git
cd AgriforestryOS

cd docker
docker compose \
  -f docker-compose.development.yml \
  -f docker-compose.farm-syntropic.yml \
  up -d
```

There is no compose file at the repo root; the local stack lives in `docker/` and uses fixed dev database credentials (`farm` / `farm`). The repo-root `.env.example` is for the sync and ETL services, and `docker/.env.prod.example` is for the server stack (`docker/docker-compose.server.yml`).

farmOS will be available at `http://localhost`. Complete the farmOS installation wizard on first run.

### 2. Install the farm_syntropic module

Once farmOS is running:

```bash
# Via Drush inside the farmOS container (run from docker/, same -f flags as above)
COMPOSE="docker compose -f docker-compose.development.yml -f docker-compose.farm-syntropic.yml"
$COMPOSE exec www drush en farm_syntropic -y
$COMPOSE exec www drush cr
```

This installs the Tree, Infrastructure, and Tree Planting asset types plus all four syntropic taxonomy vocabularies.

### 3. Connect the farmOS MCP server to Claude

```bash
# Register with Claude Code
claude mcp add agriforestryos-mcp -- uv run --project /path/to/AgriforestryOS/mcp-server agriforestryos-mcp
```

Add credentials under `mcpServers` in `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "agriforestryos-mcp": {
      "env": {
        "FARMOS_BASE_URL": "http://localhost",
        "FARMOS_USERNAME": "admin",
        "FARMOS_PASSWORD": "your-password"
      }
    }
  }
}
```

### 4. Connect QGIS to Claude

See [QGIS Integration → Installing the QGIS MCP plugin](#installing-the-qgis-mcp-plugin) above.

---

## Documentation

| Document | Location |
|---|---|
| Tree inventory data entry (field guide for Wes) | [`docs/workflows/tree-inventory-data-entry.md`](docs/workflows/tree-inventory-data-entry.md) |
| farmOS MCP server tool reference | [`mcp-server/README.md`](mcp-server/README.md) |
| Grove Consult dashboard | [`apps/consult/README.md`](apps/consult/README.md) |
| Lab prototypes and their deploy | [`labs/README.md`](labs/README.md) |
| Preprod and prod deploys, backups | [`docs/hosting/`](docs/hosting/) |
| farmOS droplet tier (Terraform) | [`infra/terraform/README.md`](infra/terraform/README.md) |
| Platform restructure decisions (2026-11-01) | [`docs/superpowers/specs/2026-11-01-consult-platform-restructure-design.md`](docs/superpowers/specs/2026-11-01-consult-platform-restructure-design.md) |
| Agent and contributor notes | [`CLAUDE.md`](CLAUDE.md) |

---

## Roadmap

### Phase 1 — Foundation ✅ (Sprints 3.5–4)
- [x] Deploy farmOS 4.x Docker stack
- [x] `farm_syntropic` module: Tree, Infrastructure, Tree Planting asset types + taxonomies
- [x] farmOS MCP server v1: 5 read-only JSON:API tools (now 8 with `spatial_query`, `list_harvests`, `harvest_summary`)
- [x] QGIS MCP plugin installed and connected to Claude
- [x] Goldberry Grove base plan loaded in QGIS (25 layers + DEM)
- [x] GeoJSON export: farmOS → QGIS layer loading script (`mcp-server/export_geojson.py`, `mcp-server/load_qgis_layers.py`)
- [ ] QGIS project template with farmOS-sourced layers + print layout
- [x] Odoo → farmOS sync service (nursery transfers → Tree assets) (`sync-service/`)

### Phase 2 — Succession + Yield (Sprints 5–6)
- [x] PostGIS container + farmOS → PostGIS ETL (`postgis-etl/`)
- [ ] QGIS → PostGIS live layers
- [x] `spatial_query` tool on MCP server (ST_DWithin)
- [ ] Succession stage progression tracking and logging
- [ ] Yield and harvest records per tree/guild
- [x] Odoo harvest → product receipt sync (`sync-service/harvest_sync.py`)
- [ ] Odoo purchase orders → pending Tree assets in farmOS
- [ ] Reconciliation report: Odoo stock vs. farmOS tree counts

### Phase 3 — Research Grade
- [ ] Carbon sequestration estimation (i-Tree / USFS allometric equations)
- [ ] Canopy cover analysis from drone/satellite imagery
- [ ] Sensor data integration (soil moisture, weather station)

---

## Development

```bash
# Run MCP server tests (no live farmOS required — all mocked)
uv run --project mcp-server pytest mcp-server/tests/ -v

# Import smoke test
FARMOS_BASE_URL=http://localhost FARMOS_USERNAME=test FARMOS_PASSWORD=test \
  uv run --project mcp-server python3 -c "import server; print('ok')"

# Grove Consult dashboard (what consult-ci.yml runs)
cd apps/consult && corepack enable && pnpm install
pnpm lint && pnpm type-check && pnpm test
```

---

## Release cadence

Changes reach production through the Grove release train (biweekly: freeze Friday, QA Monday, promote Wednesday, teardown Thursday). The farmOS services deploy to preprod on merge to `main` ([`docs/hosting/preprod-deploy.md`](docs/hosting/preprod-deploy.md)); prod and DB migrations are manual ([`docs/hosting/prod-deploy.md`](docs/hosting/prod-deploy.md)). The consult image is promoted with the storefronts through odoocker's `consult_image_tag`. As of 2026-12-06 neither automated path is running: `DEPLOY_PREPROD_ENABLED` is unset, so `deploy-preprod.yml` skips on every merge, and the consult host is gated off in odoocker (`consult_enabled = false`). Josh ruled on 2026-12-04 that the existing tailnet-only preprod host is the farmOS instance for now; no DigitalOcean droplet is provisioned for it and none is planned until a new ruling.

---

## Repository history

`main` is a fresh root cut on 2026-11-13. The earlier history, which began as a fork of farmOS 4.x, is kept as the tag `archive/farmos-fork`; the `4.x` branch is archived and takes no new work. farmOS is a dependency (the stock image plus `farm_syntropic`), not a fork, and the GitHub fork link is gone. The decision record is [`docs/superpowers/specs/2026-11-01-consult-platform-restructure-design.md`](docs/superpowers/specs/2026-11-01-consult-platform-restructure-design.md).

**Do not open pull requests against `farmOS/farmOS` or any other upstream project from this repository.** Old local clones may still have an `upstream` remote, and before the re-cut two PRs (#1078, #1080) leaked to `farmOS/farmOS` because the GitHub CLI defaulted to the parent. Always pass the repo:

```bash
gh pr create --repo Goldberry-Playground/AgriforestryOS --title "..." --body "..."
```

---

## Licence

GPL 2.0 — see [LICENSE.txt](LICENSE.txt). AgriforestryOS runs on [farmOS](https://farmOS.org), which is developed by a community of volunteers; this project builds on their work without intending to compete with or fragment the upstream project.
