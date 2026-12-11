# AGENTS.md

Guidance for AI coding agents working in this repository. This file is the
single source of truth; `CLAUDE.md` just points here.

## Orientation

Pyrolens is a profiling UI for Grafana Pyroscope — Tag Explorer, Single,
Comparison and Diff — shipped as one Go binary that embeds the built React
app and reverse-proxies the query API. `README.md` has the user-facing
description, the flags and the URL parameters.

Two decisions explain most of the code:

**The URL is the application state.** Tenant, query, time range, per-pane
selections and the group-by label are all query parameters, so any screen can
be copied to a colleague. Components change the screen by navigating, not by
holding state.

**The dependency list is deliberately tiny** — four runtime npm packages
(react, react-dom, tinycolor2, @leeoniya/ufuzzy) and the Go standard library.
Routing, charts and the UI primitives are hand-written for this reason.
Adding a dependency is a decision to raise explicitly, not a detail to slip
into a diff.

## The build coupling you will trip over first

`main.go` embeds the built UI with `//go:embed all:dist`. Nothing Go-related
compiles until that directory exists:

```console
yarn build   # -> dist/
go build .   # only works after the line above
```

This applies to `go vet` and `go test` too, since they compile the package.
CI orders its steps this way; `make build`/`make snapshot` do too. GoReleaser
itself does **not** build the UI — vite/yarn run arbitrary package code, and
that has no business executing next to a GITHUB_TOKEN with
contents:write + packages:write. `release.yml`'s `build-ui` job (no write
token) builds it and hands `dist/` to the token-bearing `release` job as an
artifact instead. If you are adding a workflow or a script that invokes
GoReleaser directly, build the UI yourself first — it will not do it for
you.

The reverse also bites: **GoReleaser's output directory must not be `dist/`**,
or `--clean` deletes the UI mid-release. `.goreleaser.yaml` points it at
`.goreleaser-dist`.

## Commands

```console
yarn install --immutable
yarn dev            # vite on :5173; PYROSCOPE_URL=... to point it elsewhere
yarn type-check     # tsc -b --noEmit
yarn lint           # eslint
yarn format         # prettier --check   (format:fix to write)
yarn test           # vitest: units, hooks and components (jsdom)
yarn test:coverage  # the same, with a report of what has no unit test
yarn test:e2e       # playwright: the real binary against captured fixtures
yarn build          # -> dist/

go test .           # server tests (needs dist/, see above; not ./... —
                     # node_modules ships real Go code the module must not walk)

make build          # yarn install + yarn build + go build -o pyrolens
make run            # build, then serve on :4041
make docker         # local image
make snapshot       # exercise the release pipeline without publishing
```

Releases are cut by pushing a `vX.Y.Z` tag: `.github/workflows/release.yml`
validates the tag, re-runs CI against it, builds the UI in a job with no
write token, then hands the built `dist/` to the token-bearing `release` job,
which runs GoReleaser for the binaries and the image.

## Where things live

- `main.go` — the entire server. Serves the embedded SPA (with an
  `index.html` fallback so deep links work), proxies
  `/querier.v1.QuerierService/*` to `PYROSCOPE_URL`, answers `/healthz`.
  Standard library only.
- `src/urlState.ts` — routing over `history.pushState`. `navigate()` writes
  params and dispatches `pyroscope:navigate`; `useRoute()` subscribes.
- `src/App.tsx` — resolves the URL into `ViewProps`, owns the tenant flow
  (single / multi / unreachable), the theme, and the default query.
- `src/queryLang.ts` — the PromQL-shaped selector: parse, format, and the
  `profile_type` pseudo-label that `splitQuery` peels off for the API.
- `src/api/client.ts` — every RPC. Connect-JSON over `fetch`, relative URLs,
  `X-Scope-OrgID` when a tenant is set, int64-as-string normalised.
- `src/hooks/` — fetch-and-render-state hooks. `src/views/` — the four
  views. `src/components/` — app UI, with `core/` holding the primitives.
  `src/components/TimeRangePicker.tsx` also hosts the global keyboard
  shortcuts; `src/hooks/useFlameGraphUrlState.ts` lifts the flame graph's
  search/sandwich into the URL; `src/clipboard.ts` is the copy helper with
  the insecure-context fallback.
- `src/components/flamebearer.ts` — Pyroscope's wire format to the columnar
  frame the flame graph consumes.
- `src/lib/flamegraph/` — **vendored**; see its `VENDORED.md` before touching
  it. Excluded from eslint on purpose, and its classes are prefixed `plfg-`
  so they cannot collide with app styles.
- `vitest.config.ts` — the test setup, built on `vite.config.ts` so tests
  resolve imports and compile TSX the way the bundle does. jsdom, Testing
  Library, and `node:assert/strict` for the assertions.
- `e2e/` — browser tests against the real binary, with a fake Pyroscope
  replaying responses captured from a real one. See `e2e/README.md` before
  touching the fixtures; a scheduled job re-captures against a live server and
  fails when the responses no longer have the shape they were recorded with.
- `src/components/timeseries-utils.ts`, `src/views/tagExplorerData.ts`,
  `src/hooks/useEditBuffer.ts` — the arithmetic and the state rules the views
  and charts would otherwise hide inside a component, kept out here so they
  can be checked directly. `yarn test:coverage` reads 0% for the views and the
  canvases because only the browser suite reaches them, which it does not
  count.

## Rules that are easy to break

Each of these was learned from a real defect, and breaking one tends to look
fine in a quick test.

### State and navigation

- A control changes the screen by calling `navigate()`. The only local state
  is an edit buffer — the query bar, the range-picker draft — that resets
  when its URL value changes.
- **Transient UI state next to an edit buffer resets with it.** The query
  bar's caret offset and open typeahead are anchored to `committedQuery`, the
  URL value, not to the draft (which changes on every keystroke). Left
  unanchored they survived the URL moving underneath — App writing the
  default query in mid-typing — and the popup then spliced a suggestion into
  the new text at an offset that meant something else entirely.
- **"Now" advances on every navigation, including one that changes nothing —
  except one whose only change is a view-only param.** That is what makes Run
  a real refresh for a relative range. A write that touches only
  `VIEW_ONLY_PARAMS` (`urlState.ts`: `fgSearch`, `fgSandwich`, `sort`) does
  not advance it and does not refire fetches — filtering data already on
  screen is not a refresh, but a no-op navigation (Run, an auto-refresh tick)
  still is. It is a cached snapshot read through `useSyncExternalStore`, so
  renders stay pure; do not call `Date.now()` during render to paper over
  staleness.
- **Every other param write is therefore also a refresh** — groupBy commits
  refire relative-range fetches, so typed input never writes per keystroke:
  keep a local draft and debounce one replace-navigation per burst (the
  flame graph search is the model, even though its own write is now
  view-only and does not itself refetch).
- **When two components write the same param, each may publish only once its
  debounce has settled on its own draft.** The Comparison panes share
  `fgSearch`; a writer that navigated on any draft/URL mismatch ping-ponged
  the other pane's value away in an infinite replaceState loop, and
  clobbered the entry Back had just reached.
- **Constructed URLs keep relative state relative.** Baking `now-1h` into
  absolute ms silently kills auto-refresh, and the NavBar carries params
  across views, so a frozen window compounds. `previousPeriodParams` /
  `swappedPaneParams` show the pattern (their comments cover the fallback
  rules); do the same in anything new that writes ranges.
- **A pane param that is absent inherits; an empty string overrides.**
  `params.get('leftQuery') ?? mainQuery` makes absence mean "follow the main
  query" — never materialize resolved values where absence was the point,
  and never write `''` where it will be read as an override.
- **The tenant header is synced outside React.** A module-level listener on
  `popstate` and `pyroscope:navigate` calls `setTenant()` before any effect
  runs, so nothing can be requested against the previous tenant. Do not move
  it into a component.
- **Switching tenant resets to `/?tenant=...`.** The old tenant's view,
  query, groupBy, pane overrides and the rest describe that tenant's world —
  its service names, its labels — and mean nothing against the new one, so a
  real switch clears every param and pathname down to the root view with
  only the new `tenant` set. The one exception is the initial pick (no
  tenant yet): a deep link to a multi-tenant instance carries params meant
  for the tenant about to be entered, so those are kept. The reset is a
  push, not a replace, so Back restores the previous tenant with its full
  context — view included — intact.

### Fetching

- **Every data hook goes through `src/hooks/useFetched.ts`.** The
  abort/loading/error protocol had six hand-written copies once and they
  drifted: one never aborted, one never cleared a stale error, one left the
  spinner stuck when disabled. Add a fetch by calling `useFetched`, not by
  pasting the shape again.
- **Derive `loading` and `error`; never reset them from an effect body.**
  When there is nothing to fetch the derived values disappear on their own.
  The effect-reset version left the spinner running forever whenever the next
  query was unparseable, and the lint rule rejects it besides.
- **A fetch that is due but has not started still counts as loading.**
  Effects run after the commit, so between a deps change and the fetch
  starting there is a render holding the previous data with nothing in
  flight; reporting "not loading" there paints an empty result as though it
  were the answer. `useFetched` compares the key a fetch was started for
  against the current one.
- **Every fetch takes an `AbortSignal`, and every path after an `await`
  re-checks `signal.aborted` before touching state** — success paths
  included, or rapid navigation writes a superseded response over the current
  one. `abort()` does nothing to a response that has already been parsed.
- **`retry()` keeps both invariants above**: the click-to-effect gap still
  counts as loading, and data validity stays per-key (a retry shows the
  previous answer while reloading). The mechanism is documented in
  `useFetched`'s header.
- **Auto-refresh must not abort work it caused** — a query slower than the
  tick interval would never complete. Ticks skip while `fetchesInFlight()`
  (client.ts) is nonzero; anything else that navigates on a timer should do
  the same.
- **A tick must not visually interrupt.** `navigate()`'s `tick` option
  (urlState.ts) marks a RefreshPicker-caused reload; `useTickNavigation()`
  lets a view compose `(loading && !tick) || startupGap` so the reload-dim
  and the loading-placeholder-over-Empty swap are suppressed for it while the
  panel meta's own "Loading…" still fires — a user-caused reload (Run, a
  param edit, Back/Forward, a Retry click) still shows both. Without this, a
  backend slower than the dim's delay pulsed the dim on every tick, and a
  settled-empty view flickered its honest Empty message to Loading on every
  one too. The marker is updated only by a navigation `advancesNow` judges
  fetch-relevant — a view-only write (fgSearch settling, mid-tick-reload)
  must not overwrite it either way, or it stops describing the reload
  actually in flight — and `retry()` (useFetched.ts), which never navigates,
  clears it through `markUserReload()` instead of a fake navigate() call.

### Building a query

- **Escape values, validate label names.** `escapeValue` for anything spliced
  between quotes — a typeahead suggestion containing a backslash silently
  queried something else — and `isValidLabelName` for a label arriving from a
  URL parameter or from server data, which could otherwise smuggle extra
  matchers into the query.
- A malformed query is not the same as an empty one; `isMalformedQuery` is
  what tells the user their query was ignored rather than silently doing
  nothing.
- **The `profile_type` pseudo-label has one shared assessment**
  (`assessProfileType`), and its three readers — `malformedQueryReason`,
  `splitQuery`, `parseQuery` — agree by construction. When they each
  re-derived their own notion, a query could be reported as ignored while
  its fetch still ran with a "last one wins" value. The user-facing message
  (`PROFILE_TYPE_MESSAGE`) fires on the same verdict but its wording is
  hand-maintained — keep it in sync when the rules change.

### Keyboard shortcuts and the clipboard

- Every binding (`y`, the `t` sequences) shares one guarded keydown listener
  in `TimeRangePicker.tsx`, registered once and reading current state
  through a ref — an effect keyed on `range` re-registered on every
  auto-refresh tick and disarmed the sequence being typed.
- **The clipboard is untrusted, asynchronous input.** `t v` parses strictly
  and applies a settled read only if its destination still matches what was
  captured at dispatch: the path, the range params it overwrites, and the
  tenant/query context it lands in — not the whole URL, or a background
  replace (the flame graph search's debounce) discards a paste the user
  expects to land. A tick passes, a real navigation discards, with no timing
  window. The parse rules and their reasons live on `parseClipboardTimeValue`
  and `pasteRange`.
- `navigator.clipboard` exists only in secure contexts; writes fall back
  (src/clipboard.ts), reads have no fallback and fail with visible feedback.

### Rendering

- **Flamebearer decoding is iterative on purpose.** A recursive walk
  overflows the stack somewhere under 7000 frames and takes the whole app
  down; keep the explicit stack in `flamebearer.ts`.
- **Axis ticks snap to local wall-clock boundaries, re-reading the zone
  offset at every tick.** The labels are rendered with local getters, so an
  epoch-aligned day tick claims a midnight it does not sit on — nine hours
  off in UTC+9. Extrapolating one offset across the range is the same bug
  reduced to an hour: across a DST transition it draws two gridlines with the
  same date and none for the next day.
- **Charts scale their marks with the same value the axis labels use.**
  Reading a peak against a gridline has to give the number on that gridline —
  scaling by the raw max while labelling with a rounded one was off by up
  to 2×.
- **No `toLocale*` for dates or numbers.** The browser's locale otherwise
  leaks into an English UI; this shipped once as Japanese era names in a date
  picker. Use the fixed helpers in `src/time.ts` and `timeseries-utils.ts`.

### Server

- The proxy's error detail goes to the log, not to the browser.
- Requests are forwarded with the upstream's `Host`, so name-based routing
  (an ingress, Grafana Cloud) reaches the right backend.
- **The proxy forwards an allowlist of headers, both directions.** The RPC
  allowlist decides which paths reach the upstream; the header allowlist
  decides which headers do — a fronting proxy's cookies and tokens, the
  visitor's IP and fingerprint stay on our side, and the upstream's
  Set-Cookie never reaches the browser. Adding a header the UI needs means
  adding it in `newProxy`, which is the point.
- **A missing file 404s; only view routes fall back to the SPA shell.**
  Anything under `assets/`, and anything whose last path segment contains a
  dot, is a file request. Falling back there hands the browser HTML with a
  script's content type, which reads as a bad deploy rather than a stale
  cache — and makes a mistyped icon path render as garbage instead of
  failing.
- The binary is PID 1 in the container, so it drains on SIGTERM rather than
  dropping in-flight queries mid-response.
- **Asset files serve identically on both encodings**: gzip goes through
  `http.ServeContent`, so HEAD, Range and preconditions match the identity
  path — a hand-rolled `w.Write(gz)` diverged on all three — and
  `/index.html` keeps its canonical redirect on both, or an intermediary
  caches a stale shell past a redeploy. The SPA-shell identity path is the
  one remaining raw `Write`.
- **The access log escapes paths** (an unauthenticated caller could forge
  log lines), never logs query strings (they carry tenant label matchers),
  and its writer wrapper must expose `Unwrap` or the proxy's per-write flush
  silently dies.

## Verifying a change

`yarn test:e2e` now covers some of what unit tests cannot — a view that stopped
rendering, a canvas left blank, a control that no longer writes to the URL, a
renamed wire field — because it drives the real binary against bytes a real
Pyroscope sent. Run it for anything beyond a pure function.

Two things about that suite are deliberate. **The browser runs as `ja-JP`**
(`playwright.config.ts`), so a `toLocale*` creeping back in fails there
instead of shipping Japanese month names to everyone but the CI runner. And
**an assertion has to be able to fail**: the fake replays the same fixture
whatever it is sent, so check what was actually requested through
`upstreamLog` rather than only that the screen looks right. Several tests
here once passed against a view that rendered nothing, because the string
they waited for was a permanent NavBar label.

Two more lessons in the same family. **A wire-shape change needs the wire
observed**: the upstream ignores unknown request fields, so a misplaced
field no-ops invisibly and client-only tests prove the code agrees with
itself — extend the fake's request log and assert through `upstreamLog` (as
`maxNodes` does). And **pin the wiring, not just the units**: every suite
once passed with `retry={undefined}` in every view — a view-level jsdom
test driving URL → hook → mocked fetch is cheap and catches exactly that.

It does not replace looking at the thing. It cannot tell you a chart is
mis-scaled, a colour is unreadable, or a layout broke, and its fixtures are a
snapshot rather than a live server. So for a change of any substance:

1. **Bring up a Pyroscope with data in it.**
   `docker compose -f dev/compose.yaml up -d` starts one and feeds it
   profiles shaped to exercise every view — see `dev/README.md`, which also
   covers the single-tenant variant.
2. **Drive the actual UI** — `make run`, then use the feature you changed.
3. **Look at it.** When a change is visual, screenshot the four views in both
   themes before calling it done (`dev/screenshot.mjs` does all eight).
   Several regressions here were invisible to every automated check and
   obvious at a glance.
4. **Confirm what is actually being served.** The binary embeds the UI at
   build time, so a stale process serves a stale app and every conclusion
   drawn from it is wrong. Rebuild, restart, and check that the asset hash
   the server returns matches `dist/`.

When a change touches what the server sends or how it is decoded, re-record
the fixtures (`e2e/README.md`) rather than editing them by hand — a
hand-written fixture only proves the code agrees with itself.

Report honestly what you ran and what you did not.

## Conventions

- Node 26 and Go 1.26, both pinned by mise (go.mod states the minimum);
  yarn 4 via corepack. **Node 25
  dropped corepack from the distribution**, so it is installed first
  (`npm i -g corepack@<version>`) wherever `corepack enable` runs — CI, the
  Dockerfile and release.yml's `build-ui` job. The version is pinned rather
  than `latest` so a freshly published release is not pulled in unvetted;
  keep the copies in step when bumping it. Do not enable corepack without
  that line: the GitHub runner has another corepack on its PATH, so CI
  passes while the Docker build fails.
- TypeScript is strict with `erasableSyntaxOnly`, so **`enum` does not
  compile** — use `const X = {…} as const` with a matching type alias.
- Prettier and eslint are CI gates (single quotes, semicolons, trailing
  commas, 2-space indent, printWidth 80); `gofmt` and `go vet` likewise.
- Styling is a plain CSS file next to the component, driven by the tokens in
  `src/theme.css`. The vocabulary is fixed: hover surfaces use
  `--action-hover`; a selected row uses `--action-selected` plus accent text;
  floating panels use `--shadow-md`, modals `--shadow-lg`; filled buttons use
  `--color-primary-strong`, which is a step darker than the accent so white
  label text stays legible. Reach for a token before inventing a value.
- **Assert on a boolean, not on a DOM node.** `assert.equal(queryBy…(), null)`
  reads fine and passes fine, but when it fails node:assert tries to diff a
  jsdom element and walks the whole document graph — a worker that dies of
  memory exhaustion a minute later instead of a one-line failure. `assert.ok(!…)`.
- Comments say why, not what — a comment earns its place by recording a
  constraint the code cannot show. Errors are for the person stuck: say what
  happened and what to do next.
- Commit messages are English: a one-line summary, then what changed and why.
  Commit as work progresses rather than one large drop.
