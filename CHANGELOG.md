# Changelog

All notable changes to router-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md); no change to the interface.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `routepat` — patterns parsed once into segments over the pattern
  string, the method set as a bitset plus the names outside RFC 9110's
  nine, and `RoutePolicy` as the trailing-slash and case choice written
  down rather than made silently.
- `routestep` — the segment scanner as a `@value` struct of four `Int`s.
  The device half, and the half both other halves call.
- `routetree` — the radix tree as a value, with conflicts refused at
  insert and the refusal naming both patterns, the segment they meet at
  and a path that reaches both.
- `routematch` — `RouteOutcome`, one variant per HTTP answer, with the
  `Allow` header on the 405.
- `routelink` — `path_for`, with five named refusals, each of which is a
  path that would have matched a different route.

### Known

- **`RouteOutcome` is the load-bearing interface.** A router that
  answers `?Route` cannot produce the `Allow` header RFC 9110 § 15.5.6
  requires on a 405, because by the time it knows it needs one it has
  forgotten which methods it passed.
- **Nothing is copied.** A parameter is a span into the caller's path.
- **The router never decodes**, and that is a security property:
  `%2F` is a slash that did not separate segments.
- **Conflicts are refused at insert.** A literal beside a parameter is
  the one case that is not a conflict, and the rule is stated.
- **`path_for` does not percent-encode**, because it cannot know whether
  the value it was handed is already encoded.
- **`@tier(embedded)` is claimed for `routestep` and nothing else**, and
  `tests/embedded_probe.nv` builds it for a Cortex-M4. The other four
  modules allocate by construction and are not claimed.
- **No dependencies.** url-nv and http-codec-nv are both absent on
  purpose; the README says why for each.

### Design notes

Public type names are unique across a whole assembly, dependencies
included, so every type and every variant here is prefixed.
`RouteSpan` because url-nv publishes `Span`; `RouteMatch`,
`RouteParam`, `RouteTree` and `RouteMethod` because the standard
library publishes `HttpRouteMatch`, `HttpParam`, `HttpRouter` and
`HttpRequest` and http-codec-nv publishes `H1Method`; `RouteScan`
because `Cursor` is a standard library type. The modules are prefixed
because `path` is a standard library module, `match` is a keyword, and
`router` and `route` are names a future package will want.

Adopting this in `compiler/stdlib/http_server.nv` would make
`http.server.router` a `RouteTree` beside the handler list: `route`
inserts into the tree and pushes the handler, dispatch matches once and
indexes, and `HttpParam` is filled from the spans when a handler is
called rather than for every route tried. `http_server_route_score`,
`http_server_sort_routes`, `http_server_match_pattern` and
`http_server_pick_route` all go, and
`http_server_method_not_allowed` gains the `Allow` header it cannot
produce today. `url_to_fs_path` does not move: it is a security
primitive about a filesystem, and this package knows nothing about
filesystems.
