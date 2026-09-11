# router-nv

**Status: NOT IMPLEMENTED — interface only.**

Every public function below is published with its signature and its
effect row, and every body is `todo()`. Installing this package works;
calling it panics with `not implemented`.

## What this is

HTTP path routing, sans-IO: a table of patterns built once, a path
matched against it without copying anything out of the path, and a link
built back from the same table.

- `routepat` — patterns, the method set, and the policies a caller picks;
- `routestep` — the segment scanner as `@value` state, which is the
  device half;
- `routetree` — the radix tree, and the conflicts it refuses at insert;
- `routematch` — a path against a tree, and the four answers;
- `routelink` — `path_for`, and the five links it refuses to build.

```
novo pkg add router-nv
novo pkg build
novo test
```

## The one example that will work

```novo ignore
use routepat
use routematch
use routetree

// A table built once at start-up, and one request matched against it.
fn dispatch(t: routetree.RouteTree, path: Str, method: Str) -> Int
    match routematch.match_path(t, path, method)
        RouteFound(m)         => m.id
        RouteMethodMiss(_, _) => 405
        RouteRedirect(_, s)   => s
        RouteMiss             => 404
```

## The load-bearing interface: `RouteOutcome`

```novo ignore
pub enum RouteOutcome
    RouteFound(matched: RouteMatch)
    RouteMethodMiss(matched: RouteMatch, allow: Str)
    RouteRedirect(to: Str, status: Int)
    RouteMiss
```

A router that answers `?Route` can say found or not found, and three of
the four things a server does next are then guesses. One variant per
HTTP answer, and each carries what that answer needs.

`RouteMethodMiss` is the one that justifies the design. RFC 9110
§ 15.5.6 makes the `Allow` header **mandatory** on a 405, and a router
that scanned its table for the path and then compared methods has thrown
the answer away by the time it discovers it needs it. Here the walk
collects the union of the method sets it passed, so the header costs
nothing extra and `allow` **is** the header's value.

## Why this is not the standard library's router

`compiler/stdlib/http_server.nv` already has one — `HttpRoute`,
`HttpRouter`, `http.server.match_pattern` — and it is a perfectly good
router for the program it is in. It is also `host`, and it cannot be
anything else: `HttpRoute` holds
`fn(HttpRequest) -> HttpResponse [io, fs, net, mutate]`, so the table
carries the effects of the handlers in it. This package holds an `Int`
the caller dispatches on, which is what lets the table be a `core` value
— and is why a device, a wasm build and a test can all hold one.

Four differences past the layer, and each of them is a thing the
existing router cannot do rather than a thing it does slowly:

| | `http.server` | router-nv |
| --- | --- | --- |
| match | linear scan, specificity score | radix walk, one pass |
| per request | two `str.split` calls **per route tried** | no allocation |
| parameters | url-decoded `Str` per route tried | spans into the caller's path |
| 405 | `path_seen: Bool` — no `Allow` possible | the `Allow` header itself |
| conflicts | not detected; one route silently wins | refused at insert, both named |
| links | none | `path_for`, with five named refusals |

`http.server`'s own source says the ordering rule exists "because the
alternative — first match wins — makes `/*` shadow everything registered
after it". That is the right fix for a list. A tree does not have the
problem: two patterns that would both match meet at the node they share,
and the insert that would have created the ambiguity fails.

**What it would take for `orbit/http-server` and the `web` row to use
this.** `http.server.router` becomes a `RouteTree` beside the handler
list: `route(method, pattern, handler)` inserts into the tree and pushes
the handler, dispatch matches once and indexes, and `HttpParam` is
filled from the spans at the moment a handler is called rather than for
every route tried. `http_server_route_score`, `http_server_sort_routes`,
`http_server_match_pattern` and `http_server_pick_route` all delete —
about 120 lines — and `http_server_method_not_allowed` grows the `Allow`
header it cannot produce today. The one thing that does NOT move is
`url_to_fs_path`: that is a security primitive about a filesystem, this
package knows nothing about filesystems, and the two should not be
confused because both are about paths.

## Conflicts are refused at insert, with both spellings named

A route table is written once at start-up. A refusal there is a failure
at boot instead of a bug report in a month — and the message names both
patterns, the segment they meet at, and **a path that reaches both**, so
a caller who disagrees with the refusal can paste it into a test.

| refused | why it is not an ordering question |
| --- | --- |
| `/users/:id` and `/users/:name` | parameter names are not part of what a pattern matches: these are one pattern written twice |
| `/files/*rest` and `/files/:name` | both match `/files/a`, and no precedence rule makes that obvious to a reader |
| two catch-alls at one node | the same, without even a spelling to tell them apart |
| `/a/:id/b` and `/a/:key/c` | `params` would mean different things at one depth, which is how a handler reads somebody else's parameter |

**Not refused:** a literal beside a parameter. `/users/me` and
`/users/:id` coexist, the literal wins, and that rule is *stated* rather
than derived — it is what every router does and what every reader
expects, and it is the one case where a precedence rule is clearer than
a refusal.

Methods do not participate. `GET /a` and `POST /a` are one route with
two methods; inserting the second merges the sets. That is what makes
`allow_header` answerable.

## Nothing is copied, and one refusal is a security property

A match answers `RouteSpan`s — offsets into the path string the caller
already holds. A handler that compares a parameter or parses it as an
integer never materialises a `Str`; one that wants the text calls
`span_str` and pays for that parameter alone.

**The router never decodes**, and `RoutePolicy.decode_params` is `false`
in both shipped policies. `%2F` is a slash that did **not** separate
segments, so a router that decoded first would match
`/files/a%2F..%2Fb` against `/files/:name` and hand the handler
`a/../b` — a traversal the client's path never contained. Decoding
happens after the match, on the span, with url-nv:

```novo ignore
use pct
use routematch

fn decoded_id(path: Str, m: routematch.RouteMatch) -> Str
    match routematch.param_str(path, m, "id")
        Some(raw) => pct.decode(raw)
        None      => ""
```

`merge_slashes` is off for the same kind of reason: `//etc/passwd` and
`/etc/passwd` are different paths, and a static-file route should be
able to tell them apart.

## Links are built from the table, not written twice

A template that writes `/users/${id}/posts` and a table that registers
`/users/:id/posts` are two copies of one fact, and the pair goes wrong
silently: the route moves, the template does not, and a reader gets a
404 on a link the site generated for them. `routelink.path_for` makes
the table the single source.

Five refusals, and each of them is a path that would have matched a
*different* route or none:

| refused | what it would have built |
| --- | --- |
| a missing value | a path with `:id` still in it |
| an unknown name | usually a misspelling, and a path with a parameter unfilled |
| a `/` in a value | `/files/a/b` out of `/files/:name` — which that pattern never matches |
| an empty value | `/users/` — and a parameter never matches an empty segment |
| a `?` or `#` in a value | a path that ends early, with the rest read as a query |

`path_for` does **not** percent-encode, and the name says so. It cannot
know whether the value it was handed is already encoded, and a builder
that encoded a half-encoded value turns `%20` into `%2520` — the bug
every framework's URL builder has had at least once. A caller pipes each
value through url-nv's `pct.encode` first.

## The device claim, and the half it covers

`@tier(embedded)` is claimed for **`routestep` and nothing else**, and
`tests/embedded_probe.nv` builds for `--target=nrf52-qemu`.

A firmware HTTP server — a sensor answering `/metrics`, a valve
answering `PUT /state` — has six routes and four kilobytes of RAM. What
it cannot afford is the list of strings `str.split(path, "/")` allocates
per route per request. What it can afford is four integers in its own
stack frame, fed the path a byte at a time as the bytes arrive off the
socket. That is `RouteScan`, every field is an `Int`, and the struct is
`@value`.

`routepat`, `routetree`, `routematch` and `routelink` are **not** in the
probe and are not claimed: a parsed pattern holds a list of segments, a
tree holds nodes, a match holds bindings, and a built path is a new
string. Every one of them allocates by construction. The claim is for
the half that fits, and this paragraph is which half.

A scan answers positions and flags rather than pieces, because splitting
a path throws away the four facts a router needs: whether the path was
absolute, whether a segment was empty, whether it ended in a slash, and
where the remainder starts when a catch-all takes over.

## The layer, and the two absent dependencies

`core` — no effects. A path is a string the caller already holds and a
match is arithmetic over it.

**url-nv is not a dependency, and the absence is a finding.** Its `Span`
is the same idea as `RouteSpan` and its percent-decoder is the one a
caller should use on a bound parameter — but a router matches the path
as it *arrived*, so this package never decodes, and taking the
dependency would put a package in the request path that this one has no
call for. It would also cost the device claim: the embedded probe builds
this package's core modules **and everything they depend on**.

**http-codec-nv is not one either.** A table is matched against a method
and a path, and both arrive as strings. `H1Method` and `H1Request` are
the shapes on the wire and belong to the server that parsed them.
Keeping this package ignorant of them is what lets the standard
library's `HttpRequest`, http-codec-nv's `H1Request` and a device's own
eight-line parser all feed one table.

openapi-nv depends on this package in the other direction: it reads a
route table and derives the paths object rather than having them typed
twice.

## Where the names come from, and the ones that were taken

Public type names are unique across the whole assembly, dependencies
included.

| here | the obvious name | why not |
| --- | --- | --- |
| `RouteSpan` | `Span` | url-nv publishes `Span`, and it is a module name in use |
| `RouteMatch` | `Match` | generic, and `HttpRouteMatch` is the standard library's |
| `RouteParam`, `RouteBinding` | `Param` | `HttpParam` is the standard library's and `Param` is what four packages want |
| `RouteTree` | `Router`, `Tree` | `HttpRouter` is the standard library's; `Tree` is certain to collide |
| `RouteMethod`, `RouteMethodSet` | `Method` | http-codec-nv publishes `H1Method`; a bare `Method` would collide with both |
| `RoutePolicy` | `Policy`, `Options` | both generic enough to collide with anything |
| `RouteScan` | `Scan`, `Cursor` | `Cursor` is a standard library type |
| module `routepat`, `routetree`, … | `router`, `route`, `path`, `match` | `path` is a standard library module, `match` is a keyword, and the other two are names a future package will want |

Variants are prefixed for the same reason: a variant is constructed by
name across the whole assembly, so `RouteMiss` rather than `Miss` and
`RouteConflictDuplicate` rather than `Duplicate`.

## The reference implementation

**matchit** for the tree, the three segment kinds, the precedence of a
literal over a parameter, and the decision to refuse conflicting routes
at insert rather than order them. **werkzeug** for the reverse direction
— `url_for`'s refusals are the five above — and for the trailing-slash
policy being a policy at all. **axum** for the observation that the
router wants to be usable without the server around it.

The oracles are matchit's own `insert_conflict` and match suites, and
werkzeug's `url_for` suite. Both are ported to
`tests/routetree_tests.nv` and `tests/routematch_tests.nv`.

Deliberately left out, and where it goes instead:

- **Handlers.** The table holds an `Int`; a table that held function
  values would carry those functions' effects and could not be `core`.
- **Middleware, extractors, state.** The `web` row on the plan.
- **Host and scheme matching.** A router matches a path. Virtual hosts
  are a dispatch *before* this one, over a header, and putting them here
  would mean every route carried a host it did not use.
- **Converters — werkzeug's `<int:id>`.** A type system bolted onto a
  string. `routematch` answers a span and the caller parses it with
  whatever it already trusts.
- **Percent-decoding.** url-nv's `pct`, after the match, on the span.
- **Query strings.** url-nv's `qs`. A router matches the path, and a
  caller that has not split the target yet has not finished parsing the
  request.
- **Priority or weight per route.** The tree's precedence rules are
  stated and total; a weight is a way to describe a table nobody can
  predict.

## Status

Every function is `todo()`. Four suites, all red, all for the same
reason — every assertion reaches `not implemented: router-nv.<fn>`,
which is the expected result until the bodies land.

```
novo test --isolate tests/routepat_tests.nv     # patterns, policies, the method set, the scanner
novo test --isolate tests/routetree_tests.nv    # insertion, and matchit's conflict cases
novo test --isolate tests/routematch_tests.nv   # matching, the 405, and werkzeug's link refusals
```

`tests/embedded_probe.nv` is not a test: it is the device claim, built
for `--target=nrf52-qemu` by the audit's `core-embedded` row.

`novo doc` renders and its examples compile.
