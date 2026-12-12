# DCC Buddy for Marmoset Toolbag

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-buddy-marmoset-dark.svg">
    <img src="docs/assets/dcc-mcp-marmoset.svg" alt="DCC Buddy for Marmoset Toolbag" width="600">
  </picture>
</p>

Typed DCC Buddy control for Marmoset Toolbag 4.03+ and 5.x. A pure-Python
Toolbag plugin executes `mset` calls on `mset.callbacks.onPeriodicUpdate`; an
external `DccServerBase` process owns MCP, discovery, jobs, and gateway
registration.

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC Buddy host matrix

**dcc-mcp-marmoset** — Marmoset Toolbag adapter and typed PBR scene/rendering skills for
DCC Buddy.

It is one of **49 host adapters** in the DCC Buddy catalog. Every adapter speaks the
same MCP protocol and builds on the same core runtime contract; each one exposes the
tools its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Showcase

![DCC Buddy Marmoset CC0 PBR lookdev](docs/images/dcc-mcp-marmoset-showcase.webp)

The adapter reconstructed Poly Haven's **Dirty Football** in a live Toolbag
5.02 session: FBX import, explicit Albedo/Normal/Roughness/Metalness/Occlusion
assignment, exact-object framing, missing-reference validation, scene save, and
1920x1080 camera render. See the [source and validation record](docs/showcase/dirty-football.md).

## Install

Install the official DCC Buddy CLI first. It is the standard installation and
readiness path for adapters, skills, and live host sessions:

```powershell
powershell -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

The installer adds the CLI to the user `PATH` but does not update the current
session. Open a **new terminal**, then verify the installation:

```powershell
dcc-mcp-cli doctor
```

Run the universal plan for this adapter. The CLI resolves a published adapter
release and emits an install plan; review the plan before execution:

```powershell
dcc-mcp-cli install --dcc-type marmoset
dcc-mcp-cli install --dcc-type marmoset --execute --json
```

The package wheel is also published directly. This is a supplement for Python
environments that need the adapter modules or the exact-plugin-path lifecycle:

```powershell
python -m pip install dcc-mcp-marmoset
```

For an exact binary, interpreter, or plugin folder, choose **Edit > Plugins >
Show User Plugin Folder** in Toolbag and copy that path. Review a non-mutating
adapter-owned plan, then execute it:

```powershell
dcc-mcp-marmoset install --json --dry-run `
  --dcc-path "C:\absolute\path\to\toolbag.exe" `
  --python "$((Get-Command python).Source)" `
  --plugin-dir "C:\path\shown\by\Toolbag"
dcc-mcp-marmoset install --json --yes `
  --dcc-path "C:\absolute\path\to\toolbag.exe" `
  --python "$((Get-Command python).Source)" `
  --plugin-dir "C:\path\shown\by\Toolbag"
```

Choose **Edit > Plugins > Refresh**, then launch **`DCC-MCP`** to open DCC Buddy. The
plugin starts one host-bound adapter process per Toolbag process; relaunching
the plugin reuses that runtime. Toolbag requires one visible plugin window to
keep callbacks alive, so the adapter uses one compact status window with the
connection state, Toolbag version, loopback port, and stop control. Closing it
stops the plugin. Run `dcc-mcp-cli wait-ready --dcc-type marmoset` and
`dcc-mcp-marmoset verify --json` to prove readiness and the typed bridge ping;
installed files alone are not readiness. See [install.md](install.md) for
status, upgrade, receipt-driven uninstall, rollback, and troubleshooting.

## Agent workflow

Shell-capable agents use the same official CLI:

```powershell
dcc-mcp-cli list
dcc-mcp-cli search --query "inspect Toolbag scene" --dcc-type marmoset
dcc-mcp-cli load-skill marmoset-scene --dcc-type marmoset
dcc-mcp-cli describe <tool-slug>
dcc-mcp-cli call <tool-slug> --json '{"max_objects":500}'
```

Use the exact slugs returned by `search`. IDE-only clients may connect to the
gateway MCP endpoint at `http://127.0.0.1:9765/mcp`.

## Bundled Skills

- `marmoset-scene` — inspect/import/save scenes, assign explicit PBR maps, control visibility,
  and render cameras.
- `marmoset-lookdev` — inspect material slots, frame a hero object or the whole scene,
  and configure camera tone mapping and exposure. This adapter does not provide OCIO transforms.
- `marmoset-diagnostics` — inspect GPU/renderer/preferences, find missing textures, release
  unused resources, inspect tooltip database availability, and control tooltip display.

## Typed tools

- `marmoset_scene__ping`
- `marmoset_scene__inspect_scene`
- `marmoset_scene__import_model`
- `marmoset_scene__create_pbr_material`
- `marmoset_scene__set_visibility`
- `marmoset_scene__save_scene`
- `marmoset_scene__render_camera`
- `marmoset_lookdev__inspect_materials`
- `marmoset_lookdev__frame_subject`
- `marmoset_lookdev__configure_color_output`
- `marmoset_diagnostics__inspect_runtime`
- `marmoset_diagnostics__validate_assets`
- `marmoset_diagnostics__set_display_tooltips`
- `marmoset_diagnostics__free_unused_resources`

The adapter deliberately exposes no arbitrary Python execution. Its bridge is
loopback-only, uses a per-launch random token, caps messages at 1 MiB, and
expires queued requests before host mutation. Camera rendering is an async Core
job backed by a monolithic Toolbag render call; check job/output state before
retrying after a timeout.

## Development

```powershell
vx uv venv .venv --python 3.12
vx uv pip install --python .venv -e ".[dev]"
.venv\Scripts\python -m pytest
.venv\Scripts\python -m ruff check src tests tools
.venv\Scripts\python -m ruff format --check src tests tools
.venv\Scripts\python tools\lint_skills.py
```

The host API contract follows Marmoset's official
[Python scripting guide](https://marmoset.co/posts/python-scripting-toolbag/)
and [Toolbag 5 Python API reference](https://www.marmoset.co/python/reference5.html).
