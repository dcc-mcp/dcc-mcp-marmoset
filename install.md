# Install DCC Buddy for Marmoset Toolbag

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-buddy-marmoset-icon-dark.svg">
  <img align="right" src="docs/assets/dcc-buddy-marmoset-icon.svg" width="32" height="32" alt="">
</picture>

This is the canonical, agent-first Install SOP for the Marmoset Toolbag adapter.
Its raw instructions URL is:

```text
https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-marmoset/main/install.md
```

## Standard CLI path

Install the official DCC Buddy CLI from the Core release assets or its installer
script, then use it for discovery, readiness, and skill loading:

```powershell
powershell -c "irm https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-core/main/scripts/install-cli.ps1 | iex"
```

The installer adds the CLI to the user `PATH` but does not update the current
session. Open a **new terminal** before running any `dcc-mcp-cli` command, then
verify the installation:

```powershell
dcc-mcp-cli doctor
dcc-mcp-cli install --dcc-type marmoset
dcc-mcp-cli install --dcc-type marmoset --execute --json
```

`install` only installs adapter files; it does not register a running host. A
`wait-ready` call here would find zero instances and time out. Start the plugin
as described in [Install](#install) first, then check readiness:

```powershell
dcc-mcp-cli wait-ready --dcc-type marmoset --timeout-secs 60
```

The adapter-owned lifecycle below remains the supported path for exact host,
interpreter, and plugin folder selection; it is not a replacement for the
standard CLI.

## Requirements and supported versions

- Marmoset Toolbag **4.03 through 4.x**, or **5.x**.
- An external Python **3.9+** environment that owns `dcc-mcp-marmoset` and
  `dcc-mcp-core>=0.22.2,<1.0.0`. Toolbag does not need those packages in its
  embedded Python.
- Permission to write Toolbag's per-user plugin folder and
  `~/.dcc-mcp/receipts/marmoset.json`.

Install or update the published wheel first:

```bash
python -m pip install --upgrade dcc-mcp-marmoset
```

The wheel ships the pure-Python Toolbag bootstrap. The installer never downloads
Toolbag and never guesses a vendor binary, plugin folder, or interpreter.

## Resolve the exact host inputs

1. In Toolbag choose **Edit > Plugins > Show User Plugin Folder** and copy the
   displayed absolute folder. This is the value for `--plugin-dir`.
2. Resolve the exact Toolbag executable or macOS application for `--dcc-path`.
3. Resolve the exact external interpreter that owns the adapter for `--python`.

Windows example:

```powershell
$toolbag = "C:\absolute\path\to\toolbag.exe"
$python = (Get-Command python).Source
$plugins = "C:\path\copied\from\Toolbag"
```

macOS example:

```bash
toolbag="/Applications/Marmoset Toolbag 5.app"
python="$(command -v python3)"
plugins="/path/copied/from/Toolbag"
```

Linux/managed-host example:

```bash
toolbag="/absolute/vendor-provided/path/to/toolbag"
python="$(command -v python3)"
plugins="/path/copied/from/Toolbag"
```

Toolbag availability is controlled by Marmoset's platform distribution. The
adapter lifecycle is cross-platform, but it cannot make an unsupported host
distribution directly usable.

Windows executable version resources and macOS `Info.plist` are used when
available. On a managed layout without reliable host metadata, pass the exact
installed value, for example `--toolbag-version 5.02`; this is explicit operator
evidence, not path-name inference.

## Install

First request a non-mutating plan. Omitting `--yes` is also plan-only.

```bash
dcc-mcp-marmoset install --json --dry-run \
  --dcc-path "$toolbag" \
  --python "$python" \
  --plugin-dir "$plugins"
```

Review the resolved host, interpreter, version, state (`fresh`, `partial`, or
`installed`), plan type (`fresh`, `repair`, or `upgrade`), receipt path, and
ordered steps. Then execute the same validated plan:

```bash
dcc-mcp-marmoset install --json --yes \
  --dcc-path "$toolbag" \
  --python "$python" \
  --plugin-dir "$plugins"
```

The installer copies a complete stage beside `DCC-MCP`, validates it, moves the
previous plugin and receipt aside, commits the staged pair, and only then removes
the backup. A commit or receipt failure restores the previous plugin and receipt.
It never performs delete-then-copy replacement.

In Toolbag choose **Edit > Plugins > Refresh**, then launch
**Edit > Plugins > `DCC-MCP`**. Keep the compact DCC Buddy status window open;
Toolbag only keeps plugin callbacks alive while that window exists.

## Status

Status is read-only and can use the default receipt without repeating host paths:

```bash
dcc-mcp-marmoset status --json
```

- `fresh`: neither a receipt nor a known plugin target was supplied.
- `installed`: receipt and plugin target agree.
- `upgrade`: the receipt records another adapter version.
- `partial`: an unreceipted target, missing receipted target, or invalid receipt
  needs an explicit repair; no user-owned path is silently removed.

## Verify to usable

```bash
dcc-mcp-marmoset verify --json
```

Verification checks include:

1. receipt ownership and exact plugin target;
2. recorded file SHA-256 digests and `server_path.txt`;
3. adapter and Core import from the recorded external `--python`;
4. fail-visible Toolbag bootstrap diagnostics; and
5. Core sidecar readiness plus the typed `marmoset_scene__ping` tool.

Exit `0` with `verify.directly_usable=true` means a registered Toolbag instance
passed the typed ping. Installed files alone are not readiness. Verification
selects by DCC type, not by the receipted host instance: with multiple Toolbag
instances it may probe a different instance. Inspect the readiness entry and
confirm it identifies the intended instance before relying on the result. If no
matching sidecar is ready, verify returns exit `40` with a start-and-verify
next step.

For additional runtime inspection:

```bash
dcc-mcp-cli list
dcc-mcp-cli search --query "Toolbag bridge ping" --dcc-type marmoset
dcc-mcp-cli load-skill marmoset-scene --dcc-type marmoset
```

## Upgrade

Upgrade requires an existing receipt and uses the same transaction and rollback
contract:

```bash
python -m pip install --upgrade dcc-mcp-marmoset
dcc-mcp-marmoset upgrade --json --dry-run
dcc-mcp-marmoset upgrade --json --yes
dcc-mcp-marmoset verify --json
```

Pass explicit host/interpreter/plugin paths again if the environment moved. A
mismatch with the receipt fails preflight instead of updating a different Toolbag
profile.

## Uninstall

Uninstall consumes only the receipt. It never searches for or deletes an
unreceipted directory.

```bash
dcc-mcp-marmoset uninstall --json --dry-run
dcc-mcp-marmoset uninstall --json --yes
```

Running uninstall again is an idempotent exit `0`. Uninstall removes the Toolbag
plugin and receipt; it does not close Toolbag, remove Toolbag, or uninstall the
external Python wheel. Remove the wheel separately only after all profiles are
uninstalled:

```bash
python -m pip uninstall dcc-mcp-marmoset
```

## JSON result and exit codes

Every verb accepts the uniform flags `--json`, `--yes`, `--dry-run`,
`--dcc-path`, and `--python`, and emits Install SOP schema version 1. Every
`next_steps` entry contains one argv array, never a shell-joined command.

| Exit | Meaning |
|---:|---|
| `0` | Plan or operation completed with the reported expected/usable state. |
| `10` | Host, version, interpreter, permission, receipt, or partial-state preflight failed. |
| `20` | Reserved for pinned acquisition or integrity failure. |
| `30` | Install, uninstall, receipt commit, or rollback failed. |
| `40` | Artifacts exist, but verify-to-usable failed. |
| `50` | A proven Windows file lock requires Toolbag restart and deferred cleanup. |

Exit `50` is never inferred from a closed host. Save work and restart Toolbag
only when the result reports a locked path or pending cleanup.

## Troubleshooting

- `plugin_dir_required`: copy the exact folder from
  **Edit > Plugins > Show User Plugin Folder**. The returned JSON contains one
  structured command template; no UI automation is attempted.
- `dcc_path_missing` or `host_version_unavailable`: pass the real host path and,
  only when binary metadata is unavailable, its exact `--toolbag-version`.
- `unsupported_toolbag_version`: use Toolbag 4.03+ in the 4.x line or Toolbag
  5.x. Toolbag 4.02 and unverified future major lines fail closed.
- `target_import_failed` or `server_executable_missing`: install the wheel into
  the exact interpreter passed to `--python`, then repeat the plan.
- `server_path_stale`: the plugin points at a different or removed adapter
  executable. Run a receipted repair/upgrade from the owning interpreter.
- `bootstrap_error`: inspect `DCC-MCP/bootstrap-error.json`. It records the UTC
  timestamp, bootstrap stage, error class, and a sanitized message; it does not
  contain a traceback. The plugin also reports the failure to Toolbag's error
  log.
- `sidecar_not_ready`: refresh and launch `DCC-MCP` in Toolbag, keep its window
  open, then repeat `verify`.
- `windows_file_lock`: save work, close/restart only the reported Toolbag host,
  then repeat the exact structured command.

The old `dcc-mcp-marmoset-install --plugin-dir ... --overwrite` entry point is
retained for compatibility and prints a deprecation warning. New automation must
use the standard lifecycle commands so it receives receipts, JSON, rollback,
version preflight, and verify-to-usable results.
