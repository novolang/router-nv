# router-nv

An HTTP server decides which handler answers a request by matching the
request's path against a set of **patterns**. That is routing. This
package is the matching, on its own: a table of patterns built once, a
path matched against it without copying anything out of the path, and a
link built back from the same table. It is a port of
[matchit](https://github.com/ibraheemdev/matchit) and of
[Werkzeug](https://werkzeug.palletsprojects.com/)'s reverse routing.
[openapi-nv](https://novo-lang.org/packages/openapi-nv) derives an API
description from a table built here.

## What routing is

A **path** is the part of a request target before any `?`, such as
`/users/42/posts`. It is a sequence of **segments** separated by `/`.
RFC 3986 section 3.3 defines it.

A **pattern** is a path with holes in it. A segment is one of three
kinds.

| Segment | Written | Matches |
| --- | --- | --- |
| Literal | `users` | that segment exactly |
| Parameter | `:id` | any one non-empty segment |
| Catch-all | `*rest` | the remainder of the path, slashes included |

A **route** is a pattern, a set of HTTP methods and an identifier the
caller chooses. Matching a path answers that identifier together with
the **bindings**: which part of the path each parameter took.

The table is a **tree** with one node per segment. Patterns that share
their leading segments share the nodes for them, so one walk of the
path decides the answer rather than a scan over every route.

A **binding** is a **span**: a start and a length into the path string
the caller already holds. Nothing is copied until a caller asks for the
text.

**Reverse routing** is the other direction: given a route's identifier
and a value for each parameter, build the path that matches it.

Every function in this package performs no input and no output. It
holds no handlers: a route carries an integer the caller dispatches on.

## Install

```
novo pkg add router-nv
```

## Example

```novo
use routelink
use routematch
use routepat
use routetree

fn main() [io]
    // A table built once at start-up. An insert that would make two
    // patterns ambiguous fails here rather than at the first request.
    let empty = routetree.tree(routepat.web_policy())
    match routetree.insert(empty, "/users/:id", routepat.methods_of([RouteGet]), 7)
        Err(c) => println("that table cannot be built: ${c.message()}")
        Ok(t)  =>
            // One request against it.
            match routematch.match_path(t, "/users/42", "GET")
                RouteFound(m) =>
                    // The parameter is a range into the path. This call
                    // is what copies it.
                    match routematch.param_str("/users/42", m, "id")
                        Some(id) => println("route ${m.id} for user ${id}")
                        None     => println("route ${m.id}")
                RouteMethodMiss(_, allow) => println("405, Allow: ${allow}")
                RouteRedirect(to, status) => println("${status} to ${to}")
                RouteMiss                 => println("404")

            // A link to the same route, built from the same table.
            match routelink.path_for(t, 7, [RouteArg { name: "id", value: "42" }])
                Ok(url) => println("link: ${url}")
                Err(e)  => println("no link: ${e.message()}")
```

## What the package contains

| Module | Contents |
| --- | --- |
| `routepat` | A pattern parsed into segments, the method set, and the policy a table is built under. |
| `routestep` | The segment walk as a `@value` struct of integers: one byte in, positions and flags out. |
| `routetree` | The tree, insertion, and the conflicts refused at insert. |
| `routematch` | A path matched against a tree, the four answers, and the bindings. |
| `routelink` | A path built back from a route's identifier and its arguments. |

## How to choose an entry point

**`routematch.match_path` is the request path.** It answers one of four
outcomes. **`match_path_head_as_get` treats a HEAD as a GET**, which is
what RFC 9110 section 9.3.2 requires of a server that does not handle
HEAD separately. **`match_id` is the shortest form**, answering only the
route identifier.

**`routetree.insert` parses the pattern and inserts.**
`insert_parsed` takes a pattern already parsed, for a caller building
many tables from one set of patterns. `would_conflict` asks without
inserting.

**`routelink.path_for` builds a link.** `path_for_with_tail` supplies
the catch-all's remainder, and `path_for_into` appends to a buffer the
caller owns.

**`routestep` is the walk with no strings in it.** See "Running on a
microcontroller".

## The rules a user needs

1. **A match answers one of four outcomes, not an optional route.**
   Each carries what the corresponding HTTP answer needs.

   | Outcome | What it means | The answer |
   | --- | --- | --- |
   | `RouteFound` | A route matched for this method | the handler |
   | `RouteMethodMiss` | The path matched, the method did not | 405 with `Allow` |
   | `RouteRedirect` | The path matches under its canonical spelling | 308 to `to` |
   | `RouteMiss` | Nothing in the tree matches | 404 |

2. **`RouteMethodMiss` carries the `Allow` header's value.** RFC 9110
   section 15.5.6 makes that header mandatory on a 405. The value is
   the method set of the route the path reached. Inserting one pattern
   again with the same id and more methods adds them to that set.
3. **A redirect is 308, not 302.** A redirect that changed the method
   would turn a POST into a GET and lose the body.
4. **Conflicting patterns are refused at insert, and the refusal names
   both.** A route table is built once at start-up, so a refusal there
   is a failure at boot rather than a wrong answer months later. The
   `RouteConflict` names both patterns, the segment they meet at, and a
   path that reaches both.

   | Refused | Why |
   | --- | --- |
   | `/users/:id` and `/users/:name` | Parameter names are not part of what a pattern matches. These are one pattern written twice. |
   | `/files/*rest` and `/files/:name` | Both match `/files/a`. |
   | Two catch-alls at one node | The same, with no spelling to tell them apart. |
   | `/a/:id/b` and `/a/:key/c` | The bindings would mean different things at one depth. |

5. **A literal beside a parameter is not a conflict.** `/users/me` and
   `/users/:id` coexist and the literal wins. At each node a match tries
   the literal children, then the parameter, then the catch-all, and a
   walk that fails further down comes back and tries the next, so
   `/users/me/posts` still reaches `/users/:id/posts` when nothing
   continues from `/users/me`.
6. **Methods do not participate in a conflict.** `GET /a` and `POST /a`
   are one route with two methods: insert the pattern again, spelt the
   same way and with the same id, and the sets merge. The same pattern
   under another id is a conflict.
7. **A parameter never matches an empty segment**, and a catch-all
   matches the remainder including its slashes. `/files/*rest` matches
   `/files/` with an empty rest, and does not match `/files`.
8. **A pattern may end in a slash.** `/docs/` is a different pattern
   from `/docs` under the strict and the redirecting policies, and the
   same pattern under `RouteTrailingIgnore`.
9. **A binding is a range into the path, not a string.**
   `routematch.param_str` is the call that copies one, so a handler
   that reads one parameter of four pays for one.
10. **The router never decodes before matching, and that is a security
    property.** `%2F` is a slash that did not separate segments. A
    router that decoded before matching would match `/files/a%2F..%2Fb`
    against `/files/:name` and hand the handler `a/../b`, a traversal
    the request's path never contained. A policy with `decode_params`
    set makes `param_str` decode the text it copies, after the match.
11. **A run of slashes is not collapsed unless the policy says so.**
    `//etc/passwd` and `/etc/passwd` are different paths, and a
    static-file route should be able to tell them apart. A policy with
    `merge_slashes` set matches them as one.
12. **Case folding is ASCII only.** Full Unicode case folding needs a
    table, and it would make `/İ` and `/i` the same route on some
    machines. A URL whose meaning depends on a locale table is a
    security bug.
13. **Pass `match_path` the path, with the query already removed.**
    This package does not parse a URL.
14. **`routelink.path_for` refuses five things**, each of which would
    build a path that matched a different route or none. A catch-all
    takes its value from an argument named after it, where `/` and an
    empty value are allowed, or from `path_for_with_tail`.

    | Refused | What it would have built |
    | --- | --- |
    | A missing value | a path with `:id` still in it |
    | An unknown parameter name | a path with a parameter unfilled |
    | A `/` in a value | `/files/a/b` from `/files/:name`, which that pattern never matches |
    | An empty value | `/users/`, and a parameter never matches an empty segment |
    | A `?` or `#` in a value | a path that ends early, with the rest read as a query |

15. **`path_for` does not percent-encode.** It cannot know whether the
    value it was handed is already encoded, and encoding a half-encoded
    value turns `%20` into `%2520`. Pipe each value through url-nv's
    `pct.encode` first.
16. **Build links from the table, not from a template.** A template
    that writes `/users/${id}/posts` beside a table that registers
    `/users/:id/posts` is one fact written twice: the route moves, the
    template does not, and a reader gets a 404 on a link the site
    generated.

## The two policies

A policy is chosen once and carried with the tree.

| Field | `strict_policy()` | `web_policy()` |
| --- | --- | --- |
| `trailing` | `RouteTrailingStrict` | `RouteTrailingRedirect` |
| `case_rule` | `RouteCaseSensitive` | `RouteCaseSensitive` |
| `decode_params` | false | false |
| `merge_slashes` | false | false |

`RouteTrailingStrict` makes `/users` and `/users/` different paths,
which is RFC 3986's own reading and the right default for an API.
`RouteTrailingRedirect` matches both and reports the canonical
spelling, so a website has one URL per page and tells a search engine
which one. `RouteTrailingIgnore` matches both and says nothing.

## Running on a microcontroller

novo-lang lets a package state which of its modules can run on a device
with no heap allocator, and the compiler checks that claim on every
build. Here the claim covers `routestep` and nothing else.

A firmware HTTP server, such as a sensor answering `/metrics` or a
valve answering `PUT /state`, has a handful of routes and a few
kilobytes of RAM. What it cannot afford is the list of strings that
splitting the path on `/` allocates, once per route tried. What it can
afford is four integers in its own stack frame, fed the path a byte at
a time as the bytes arrive off the socket. `RouteScan` is that struct,
and every field is an integer.

```bash
novo build --target=nrf52-qemu tests/embedded_probe.nv
qemu-system-arm -machine mps2-an386 -nographic -semihosting -kernel embedded_probe.elf
```

The first command builds a Cortex-M4 executable, and the second boots
it under QEMU, where it walks two paths a byte at a time, checks
thirteen answers and prints `PASS: router-embedded`.
`bash tests/alloc_scan.sh` reads the compiled code and checks that no
function in `routestep` calls the allocator.

The scan answers positions and flags rather than pieces, because
splitting a path throws away four facts a router needs: whether the
path was absolute, whether a segment was empty, whether it ended in a
slash, and where the remainder starts once a catch-all takes over.

`routepat`, `routetree`, `routematch` and `routelink` are outside the
claim. A parsed pattern holds a list of segments, a tree holds nodes, a
match holds bindings, and a built path is a new string.

## What is not included

- **Handlers.** The table holds an integer. A table holding function
  values would carry those functions' effects and could not declare no
  effects itself.
- **Middleware, extractors and shared state.** Those belong to a web
  framework built over this.
- **Host and scheme matching.** A router matches a path. Choosing by
  virtual host is a dispatch before this one, over a header, and
  putting it here would make every route carry a host it does not use.
- **Typed parameters, such as Werkzeug's `<int:id>`.** A match answers
  a span and the caller parses it with whatever it already trusts.
- **Percent-decoding.** See rule 9.
- **Query strings.** See rule 12.
- **A priority or weight per route.** The precedence rules are stated
  and total. A weight is a way to describe a table nobody can predict.
- **A dependency on url-nv or on an HTTP package.** A method and a path
  arrive as strings, which is what lets the standard library's
  `HttpRequest`, http-codec-nv's `H1Request` and a device's own
  eight-line parser all feed one table.

## Related packages

- [openapi-nv](https://novo-lang.org/packages/openapi-nv) derives an
  OpenAPI paths object from a table built here, and compares a
  hand-written document against one. It depends on this package.
- [url-nv](https://novo-lang.org/packages/url-nv) percent-decodes a
  bound parameter after the match, percent-encodes a value before
  `path_for`, and splits a request target into a path and a query.
- [http-codec-nv](https://novo-lang.org/packages/http-codec-nv) reads
  the request whose method and path are matched here.
- [static-nv](https://novo-lang.org/packages/static-nv) serves files,
  and is what a catch-all route usually hands off to. Its path resolver
  is a separate security question about a filesystem, which this
  package knows nothing about.
- `std.http_server` in the standard library has a router of its own. It
  is `host`, because its route table holds handler functions and
  therefore their effects. It scans linearly, splits the path per route
  tried, does not detect conflicting patterns, cannot produce an
  `Allow` header, and has no reverse routing.

## Tests

```bash
novo test tests/routepat_tests.nv     # patterns, policies, the method set, the scanner
novo test tests/routetree_tests.nv    # insertion, the conflicts and their messages
novo test tests/routematch_tests.nv   # matching, the 405, the redirect, and links
novo test tests/routeprop_tests.nv    # the matching rules as properties over generated tables
bash tests/coverage.sh                # line coverage over src/, merged across the suites
bash tests/alloc_scan.sh              # nothing in routestep allocates
```

The reference implementations are matchit, for the tree, the three
segment kinds, the precedence of a literal over a parameter and the
decision to refuse a conflict at insert, and Werkzeug, for the reverse
direction and for the trailing-slash rule being a policy. The conflict
pairs are those of matchit's `insert_conflict` suite, and the link
refusals those of Werkzeug's `url_for` suite. RFC 9110 section 15.5.6 is
where the `Allow` header requirement comes from.

`routeprop_tests.nv` checks the rules above as properties. A seeded
generator builds tables of up to forty patterns, and for every route
the tree accepts: a path built by `path_for` reaches the route and
binds its values; the accepted routes inserted in the opposite order
answer the same; a method outside the route's set is a 405 whose
`Allow` is the set; `%2F` stays inside its segment; the ASCII case rule
matches a literal in any case; a trailing slash is a miss under the
strict policy and a redirect under the web policy; and the pattern with
its parameters renamed is refused.

`tests/embedded_probe.nv` is the program that shows `routestep` runs on
a microcontroller with no heap allocator.

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
