# Changelog

All notable changes to router-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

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
