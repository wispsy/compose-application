<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/wispsy/compose-application/main/docs/assets/compose-application-avatar.png" width="75" alt="" /></td>
    <td>
      <h1>compose-application</h1>
      <a href="https://github.com/wispsy/compose-application/actions/workflows/checks.yaml"><img src="https://img.shields.io/badge/CI%20%F0%9F%8D%91-private-blue" alt="CI 🍑 | private" /></a>
      <a href="https://pypi.org/project/compose-application/"><img src="https://img.shields.io/pypi/v/compose-application" alt="pypi | version" /></a>
      <a href="#quickstart"><img src="https://img.shields.io/badge/python-3.14%2B-blue" alt="python | 3.14+" /></a>
    </td>
  </tr>
</table>

Initial PyPI preview: **0.1.0a1**. Optional profiles use published independent
packages; generated projects select exact package-index versions.
[Wispsy Releases](https://github.com/orgs/wispsy/projects/31) distinguishes
published artifacts from main development. Historical qualification manifests
remain unchanged; index qualification uses docs/release-sources-v1.json.

The optional [compiled validation reference](https://github.com/wispsy/compose-application/blob/main/docs/validation-reference.md)
selects the expose-api Enforce Type adapter explicitly and qualifies it through
persistent checked HTTP and independent process restart.

Optional composition of typed storage, APIs and spatial interfaces.

`compose_application` is the application integration home for **Cohesion Block A**.
It coordinates optional use of `backpack-store`, `expose-api` and `spatial-ui`,
with `enforce-type` validation and a pocket-python Track B application target.

- Repository: `wispsy/compose-application`
- Distribution: `compose-application`
- Import: `compose_application`
- Python: 3.14 or newer
- Runtime dependencies: none in the initial package foundation

The component libraries remain independently useful and independently released.
Application profiles explicitly select integrations and dependencies. The source
provides owned persistent REST and typed UI references. Track B browser-local
runtime support retains its separate application gates.

## Quickstart
```sh
python -m pip install compose-application
python -m compose_application.projects ./garden-board --name garden-board --profile service
```
The generated project contains its own dependency and application configuration.
See [reference projects](#reference-projects) to run the generated service.

## Plan and development queue

- [Tabular Interfaces plan](IMPLEMENTATION_PLAN.md) and
  [cross-repository Project](https://github.com/orgs/wispsy/projects/19)
- [Cohesion Block A Project](https://github.com/orgs/wispsy/projects/18)
- [Architecture charter](https://github.com/wispsy/compose-application/blob/main/docs/cohesion-block-a.md)
- [Shared contract register](https://github.com/wispsy/compose-application/blob/main/docs/contracts.md)
- [Track B workload and prerequisite probes](https://github.com/wispsy/compose-application/blob/main/docs/track-b-workload.md)
- [Roadmap and owning issues](https://github.com/wispsy/compose-application/blob/main/docs/roadmap.md)

Issues hold scope, acceptance criteria and dependencies. The organization Project
coordinates the repositories without replacing their existing development queues.
The initial batch establishes contracts, canonical storage naming, the validation
adapter and an extraction inventory of Pretty Notebook's storage behavior.

## Development

Build both distributions with `uvx --from "evok==0.8.0" ev build --backend declared`.

```sh
uv sync --locked
uv run --locked python scripts/check_contracts.py
uv run --locked python -m unittest discover -s tests
uv run --locked python scripts/check_distribution.py
```

The distribution check builds and installs both wheel and source distributions
into independent temporary environments outside the checkout. CI runs it on
Linux, macOS and Windows using Python 3.14.

The initial preview is published as `compose-application==0.1.0a2`. See the [MIT license](LICENSE.md) and the selected deployment profile.
## Service composition

The optional [CPython service profile](https://github.com/wispsy/compose-application/blob/main/docs/service-profile.md) provides explicit
configuration and an asynchronous application context owning validated storage,
the typed resource and the ASGI app. Install with `uv sync --extra service`;
base imports remain independent of the integration packages.

The [persistent REST reference](https://github.com/wispsy/compose-application/blob/main/docs/rest-reference.md) adds synthetic work-item
CRUD with checked revisions and real HTTP/process-restart acceptance. Run
`python -m compose_application.reference check` in the selected service environment.

The [compatibility matrix](https://github.com/wispsy/compose-application/blob/main/docs/compatibility.md) qualifies immutable minimum
and current development profiles, installed artifacts and code-upgrade recovery.
CI retains exact per-platform receipts; browser application acceptance remains
separate from CPython service support.

## Typed UI reference

The optional [persistent typed UI](https://github.com/wispsy/compose-application/blob/main/docs/ui-reference.md) combines public spatial-ui
forms with the checked REST reference. Use `uv sync --locked --extra ui`, then
`uv run --locked --extra ui python -m compose_application.ui serve --database ./work-items.sqlite3`.
The preview remains on loopback, with independent browser drafts, checked edits,
explicit conflict/merge choices and durable SQLite records. The `check` command
provides 15 form/REST checks across process restart; CI also exercises the actual
UI in Chromium and the optional profile in installed wheel/source environments.

The optional [protected native live reference](https://github.com/wispsy/compose-application/blob/main/docs/live-reference.md) adds
same-origin cookie verification, per-principal native UI sessions and persistent
single-record WebSocket snapshots. Install with `uv sync --locked --extra live`.
The caller supplies existing credentials and a WebSocket-capable ASGI host;
publication and public hosting remain separate.

## Reference projects

Create a small application-owned reference with an explicit profile:

```sh
python -m compose_application.projects ./garden-board --name garden-board --profile ui
cd garden-board
uv sync
uv run garden-board check
uv run garden-board serve --database ./work-items.sqlite3
```

Select `service` for checked REST, `ui` for the loopback typed workspace, or
`live` for a protected native ASGI factory with caller-supplied credentials,
origin and host. Each project selects the exact qualified composition preview from PyPI.
Generation installs nothing. Matching repeat requests leave owner edits and
data untouched. See the [layout, setup and acceptance](https://github.com/wispsy/compose-application/blob/main/docs/reference-projects.md).

The optional [persistent read-only and editable table reference](https://github.com/wispsy/compose-application/blob/main/docs/tabular-reference.md)
provides dataset sorting, literal search, column controls and pagination over
protected registered records without changing stored values or revisions.
Explicit editable mode adds checked scalar saves, preserved conflict drafts
and process-restart acceptance; a separate headless example uses the same rows.

## Terminal applications

Generate an application-owned Expose Interface + Carets project with:

```sh
uv run python -m compose_application.projects ./progress-desk --name progress-desk --profile terminal
cd progress-desk
uv sync
uv run progress-desk check
uv run progress-desk terminal
```

`TerminalProjectSpec` selects independent published library versions and reuses
the existing exclusive creation/repeat-preservation behavior. Generated source
owns the finite application service, Carets model and typed commands; it does
not require a Compose Application runtime. `check` is headless; interactive
terminal input currently requires POSIX. Existing service/ui/live source
selections remain compatible. See [terminal projects](https://github.com/wispsy/compose-application/blob/main/docs/terminal-projects.md).
