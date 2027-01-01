# aismith-site-seed — the canonical public-site scaffold

> **This repo is the agent-direct build substrate** (`as-site-build-agent.md` §5). A site build
> clones it, then re-skins `tokens.css` + rewrites `src/content/*` + updates `vite.config.ts`
> `pages` for the client's route set. The frozen spine (`src/components/spine/*`, `src/styles/spine.css`)
> is reproduced **verbatim from `as-site-seed-spine.md`** and is never edited per site.
>
> **Tracks:** site-contract **1.6.7** · spine-standard **v0.11.1** (em-dash-clean). Reconstructed from
> **2026-07-14:** additive Band `ambient` prop (per-skin quiet motion behind CTA bands: embers / node network / dotted grid, gated by `[data-skin]`, reduced-motion safe). Spine files touched: `primitives.tsx`, `spine.css`. From the Claude Design CtaBand handoff; first consumer aismith-site.
> the markdown-of-record (`as-site-seed-spine.md` + `as-site-seed-instance.md`) on the proven TanStack
> Start + Netlify toolchain. **Green:** `vite build` + `node agents/site/verify.mjs . --seed . --charter aismith-site-charter.md` exit 0.
>
> The instance shipped here is the **AI Smith reference site** — the worked example to overwrite.

---

# Public Site — TEMPLATE (AI Smith instance)

The fleet-manufacturable public-site seed. Conforms to `as-site-spine-standard.md`.
This copy is skinned and composed for **AI Smith** — the spine's first instance.

## The contract in one breath
**Spine never changes. Skin is one file. Content is config.** A new site =
clone this → re-skin `tokens.css` → fill `content/site.config` + `content/*` → compose
pages from spine components → pick optional modules. **No spine file is edited.**

## Before you start: scaffold + Step 0 (read first)
This seed is an **overlay, not a whole project.** It ships source files only (no
`package.json`, `app.config`, router entry, `routeTree.gen.ts`, or HTML shell). The build is
**agent-direct**: Claude Code clones the runnable substrate (`AISmithFactory/aismith-site-seed`,
a fresh **TanStack Start + SSR** scaffold), then writes these files into the repo over it.
- **Pin the scaffold version** (check `package.json`). This seed was authored against the
  **TanStack Start / Router v1** API surface: `createRootRoute`, `createFileRoute`, `head()`,
  `HeadContent`, `Scripts`. If the substrate differs, adapt the four route/`__root` touchpoints;
  the durable value (tokens + spine.css + components + composition) is framework-agnostic React.
- **Step 0 — backend posture (S5.4), before the first build prompt.** This site is
  **`no-db`**: **provision no managed backend** (never Lovable Cloud or any other auto-provisioned
  data surface). A provisioned backend behind a no-db site is a data surface the charter forbids
  and the audit fails. (This is the inverse of the hub lesson, where you *connect* Supabase first.)
  Only an anon-view read-pipe site connects anything, and then only the hub's existing project,
  read-only.
- `__root.tsx` owns the document shell here: it hard-sets `<html lang="en-GB">` and renders
  `HeadContent` + `Scripts`. Do not let the substrate supply a second shell.
- **The agent writes every file into the repo** — `.tsx` files are authored directly, not pasted,
  so the old paste-loop hazards (angle-bracket stripping, a per-prompt file ceiling) do not apply.
  See `SCAFFOLD.md` for the pinned build target and `functions/DEPLOY.md` for the Supabase Edge
  Function shape and its repo-via-pipe deploy.

## File classification -- SEED-SPINE / SEED-INSTANCE / UNRULED

**Re-measured 2026-09-06 at `main` `5e77d77f`; CLOSED the same day at `cef3a063`.** A file is
classified when canon says whether it is **SEED-SPINE** (identical across every site at one
contract version) or **SEED-INSTANCE** (per client). Measured 2026-08-14 at `d719e03b`, **nine of
the seed's own files were neither** (15.3%), and the seed is the upstream floor under
`aismith-site`'s 103 of 170. One of the nine, `src/router.tsx`, was declared SEED-SPINE at
site-contract 1.8.19 and is in the gate's baseline via `EXTRA_SPINE`. The other eight are
classified below. **Nine of nine, and the UNRULED group is empty.**

**Four were classified here on 2026-09-06 because existing canon already decided them.** Each
restates an instruction that is already written down somewhere; none is a new rule.

| File | Class | The statement it follows |
|---|---|---|
| `vite.config.ts` | **SEED-INSTANCE** | `prompts/builds/site-build.md` instructs the builder to *update `vite.config.ts` `pages` to match* the client route set. A file canon tells a builder to edit cannot be identical across sites. |
| `netlify.toml` | **SEED-INSTANCE** | Per-site deploy configuration (site name, redirects, headers). Nothing shared claims it. |
| `.gitignore` | **SEED-INSTANCE** | Per-repo hygiene; a site adds its own ignores and no check reads it. |
| `backlog.md` | **SEED-INSTANCE** | This repo's own open work. A site forking it would inherit the seed's backlog, which is plainly wrong. |

**The remaining four were RULED SEED-INSTANCE by the operator on 2026-09-06.** They had been
left UNRULED deliberately rather than through oversight: each binds the whole fleet the moment
it is called, and PR #19 recorded the cost of both readings beside each file so the ruling would
be one line rather than a re-investigation. It was taken as one decision for all four.

| File | Class | The cost of the reading that was not taken |
|---|---|---|
| `package.json` | **SEED-INSTANCE** (ruled 2026-09-06) | SEED-SPINE would mean every site's dependency set is byte-identical to the seed's, so a site adding one dependency goes red on `[1b]`. A site MAY add a dependency; the seed's own pins remain the authored-against set and are asserted by `SCAFFOLD.md`, not by the gate. |
| `package-lock.json` | **SEED-INSTANCE** (ruled 2026-09-06) | Follows `package.json` and cannot be classified apart from it, so it takes the same class for the same reason. |
| `tsconfig.json` | **SEED-INSTANCE** (ruled 2026-09-06) | SEED-SPINE would freeze compiler settings a site cannot extend. The cost of this reading is real and is stated rather than hidden: a site that LOOSENS these settings breaks the spine silently rather than visibly, and nothing in the gate sees it. |
| `public/_headers` | **SEED-INSTANCE** (ruled 2026-09-06) | A security posture that arguably should be identical everywhere. Ruled per-site; making it identical fleet-wide is a separate act, not a record. |

**The gate's baseline moves by ZERO paths, and that is what "widen accordingly" comes to here.**
`agents/site/verify.mjs` covers **26 files** at this sha (every file under
`src/components/spine/`, `src/styles/spine.css`, and `src/router.tsx` via `EXTRA_SPINE`).
`EXTRA_SPINE` is the SEED-SPINE baseline and holds SEED-SPINE paths only. **All eight files
classified above are SEED-INSTANCE, so none of them is a baseline path** and the baseline stays
at 26. A SEED-INSTANCE ruling widens the baseline by zero by definition: putting a per-client
file in a byte-identity baseline would red every site that exercised the very per-client licence
the ruling grants, and would be **a gate enforcing a rule no document states**, which is exactly
what `EXTRA_SPINE`'s own comment forbids.

**Two documents disagree about where this classification belongs and the disagreement is open.**
The backlog row asks for it *in the seed's own canon*, which is this file. `verify.mjs`'s
`EXTRA_SPINE` comment says a path is added *only after canon declares it*, naming
`as-site-seed-spine.md`'s file manifest (site-contract 1.8.19) as that canon. Those are different
documents. This block is the seed-side half; the manifest is a stamped Factory file and is not
edited from here, and it carries a sentence -- *the four that remain unclassified are named in
the instance doc* -- that this ruling retires.

## Layout

## The gate's own harness, and the two operands it reads

`agents/site/verify.mjs` is the mechanical gate. `agents/site/verify.selftest.mjs` beside it is the
harness that can FAIL it: it generates a fixture site per case, mutates exactly one thing, and
asserts the finding. Run it bare, from the repo root, with no arguments and no network:

```
node agents/site/verify.selftest.mjs      # exit 0 = every case behaved as specified
```

It is bound in `.github/workflows/site-verify.yml` as its own step, so a change to `verify.mjs`
that silences a check fails the gate rather than passing it quietly. Its SCOPE is stated in its own
header and printed at the end of every run: it covers the checks added on 2026-09-18 and the `[8]`
fill-in branches, not the sections that predate them.

### The `lanes` block, which is what `[9]` reads

`[9] S8 PER-LANE RECORD` is **opt-in**: with no `--brief` it reports NOT ARMED and fails nothing.
Pass `--brief <file>` and it reads ONE fenced block out of that file and nothing else in it, the
same declare-then-enforce shape as `[5]`'s ```routes block. `as-site-intake-standard.md` S8 owns the
requirement; this is the grammar, stated here so a brief author has a source that is not the
checker:

````
```lanes
content: consumed=<what went in>; looked-for=<what it went looking for>
facts: consumed=...; looked-for=...
brand: consumed=...; looked-for=...
enrichment: consumed=...; looked-for=...
intent: consumed=none supplied; looked-for=scope and emphasis
```
````

- One line per lane, `<lane>: consumed=<...>; looked-for=<...>`. **Both halves are required**, and
  a lane that came back thin still owes a record saying so.
- The five lane names are S3's: `content`, `facts`, `brand`, `enrichment`, `intent`. A name S3 does
  not declare is read and reported, never scored.
- `#`-prefixed lines inside the block are ignored. Nothing OUTSIDE the block is read as a record.
- **The check cannot prove a lane was run**, and it says so in its own output. A lane that was never
  run and whose line was written anyway passes it. What it proves is that the record EXISTS and
  names every lane, which is the half a document cannot do.

### `--hue-N` grounds beyond `<Section hue>`

`[2]`'s composed-ground discovery reads a LIST of hue carriers, `HUE_CARRIERS` in `verify.mjs`, one
line per markup attribute that puts a `--hue-N` slot under something: `data-hue` (`<Section hue>`,
handled through the `[data-hue]` cascade) and `data-hue-bar` (`<TierCard hue>`, whose
`.tier-card .tier-ico` paints `var(--tier-ink, var(--on-dark))` on that ground, `--tier-ink` being
the slot's own `--hue-N-ink`, set by each `[data-hue-bar="N"]` block; `[2]` scores the icon through
that chain, so a skin that declares the hue and no ink is scored on its `--on-dark` fallback).
**Extend it by adding a line**, naming the component that renders the attribute and the
`spine.css` anchor that grounds it.
A `data-hue*` attribute that no entry names is reported as UNSCORED rather than silently skipped,
so the list decaying is a finding. The sweep reads the spine components, every attribute selector
in `spine.css` and the content and route markup, because a carrier need not have a component
(`data-hue-tint` has none by design). `HUE_FAMILIES` decays the same way: a family `spine.css` keys
on a hue number, by attribute or by class (`.x-hue-N`), that no entry matches is named, since its
slot count is otherwise unchecked.

Each entry also says whether the attribute's own block may ground what carries it (`grounds`).
`data-hue` does. `data-hue-bar` and `data-hue-tint` (R120, the declared way to borrow a hue as a
band or tint) are `grounds: false`: their blocks set one indirection property and nothing else, and
`[2]` FAILS such a block that sets `background`, `color` or any `--sec-*`, in the valued form
(`[data-hue-tint="3"]`) and the bare one (`[data-hue-tint]`). A slot a carrier composes is read from
a component's `hue` prop or from the attribute written on an element directly.

### What `[2]`, `[4]` and `[10]` gained on 2026-10-11 (brief W13 and its review fold)

Each one has a planted negative and a green control in `verify.selftest.mjs` (C7 to C12).

- **Form field edge, 3.0 (R121, WCAG 1.4.11).** The `.form-card input` border token, flattened over
  the field's own background, is scored against the field and against the card (`.form-card`'s
  background and every `[data-card-ground]` override). The `:focus` rule's border token is scored
  against the same grounds, because the rest rule sets `outline: none` and that border is the only
  focus indicator. Every operand is read out of `spine.css`.
- **Crumb inks, 4.5 (R122).** `SECTION_INK_RULES` lists the rules that paint text directly on the
  section ground (`.crumb`, `.crumb a`, `.crumb a:hover`). Each `color` is resolved as the cascade
  resolves it on every tone ground and every composed hue cell. Extend it by a line. On the
  **accent** ground (large display only by S2.3/S4.3, and a crumb is 12.5px text) the pairs are
  asserted when a `<Crumb>` is composed in an accent-tone Section, and otherwise printed with their
  ratios as an advisory line, never dropped.
- **The AA denominator** says how many DISTINCT ink/ground pairs the assertions cover, since a pair
  two labels reach is asserted twice.
- **Six hue slots (R112).** `HUE_SLOTS` is 6, and every family in `HUE_FAMILIES` (`[data-hue]`,
  `.em-hue-N`, `data-hue-bar`, `data-hue-tint`) must carry all six.
- **`[4]` the link-preview card (R221).** Where `site.config` declares `og.image`, the file it names
  under `public/` must exist, be under 300 KB, be 1200 x 630, and be what `og.type`, `og.width` and
  `og.height` say it is (read from its PNG or JPEG header). A card on another host is REVIEW. And
  `og.locale` must state the same language as the `<html lang>` `__root` hard-sets.
- **`[10]` PHONE MENU (R125).** The media block that hides the desktop `.nav` and draws `.nav-open`
  is found, and then every rule in the file whose selector ends at a `.nav-open` `.submenu` is read
  through the cascade (`!important`, specificity, source order), at the top level or in any block
  that can apply at phone width. Each `.submenu` must be static, shown, untransformed, indented under
  its parent, displayed, and neither collapsed to no height nor clipped.

### What `[2]`, `[5]` and `[11]` gained on 2026-10-11 (brief W14)

Each one has a planted negative and a green control in `verify.selftest.mjs` (C13 to C16).

- **Every skin block on its own (R110).** `tokens.css` admits a second skin as a selector ending in
  `:root`, written `[data-skin="x"]:root`. `[2]` read the whole file as one map, so the later block's
  values won and the other skin was never scored. Now the base is every `:root` block with no
  `data-skin`, and each skin is scored as its own map laid over the base, as the cascade lays it
  (the skin's selector outranks `:root`, wherever the blocks sit). A skin's lines carry its name, and
  only the lines that differ from the base pass are printed, then one line with the skin's own
  denominator. A colour the skin declares with a value `[2]` cannot read is dropped from its map and
  named, never scored at the base value.
- **Every declared hue slot, whatever N (R110).** The `--hue-N` / `--hue-N-ink` and `--hue-N-text`
  pairs are read from the slots the skin declares, not from a bound, and a pair is derived only where
  the map declares both its ink and its ground, so a slot with no `--hue-N-text` adds its ink pair
  alone. The AA denominator's `derived` count no longer carries inert pairs a slot cannot assert, and
  now counts the accent-ground pair.
- **Hue grounds through a component prop or an inline style (R063).** A component anywhere under
  `src/` whose body writes a destructured prop as its `background` (zuidgeluid-site's
  `<IlluStage sheet>`) composes a ground wherever the markup passes it a flat `var(--hue-N)`, and so
  does an inline `style={{ background: "var(--hue-N)" }}`. On that ground `[2]` scores the colour the
  component or the style declares and, for literal text inside the tag, the enclosing Section's ink.
  A gradient or `color-mix()` ground is named and not scored. The line also counts the
  `var(--hue-N)` references in the markup it did not place as a ground (fills, strokes, borders, or
  values routed through data), and the AA denominator says how many slots each route composed. The
  markup it reads is `src/content` and `src/routes`, and the line says so: every `var(--hue-N)` in a
  site's own markup elsewhere under `src/`, outside the spine, is counted by file as not read.
- **`[5]` reads route paths by TanStack Router's file convention (R111).** A directory and an
  unescaped `.` each end a segment (`takken.kapoenen.tsx` and `takken/kapoenen.tsx` are both
  `/takken/kapoenen`), `[x]` escapes, `index` and a final `route` are their parent's page, `_x`
  layouts and `(x)` groups are not in the URL, a trailing `_` is dropped, `.lazy` is its route's lazy
  half, and a `-` prefix is not a route. A file with no path of its own is named, not reconciled.
- **`[11]` BUILD OUTPUT (R109).** The prerender crawl writes every local link it follows as TEXT, so
  a linked `public/` binary was corrupted in `dist/` while the build reported success.
  `vite.config.ts` now sets `prerender.filter` to crawl plain page paths only (no `?`, `#` or file
  extension), and `[11]` fails a build where a `public/` file that a built page links with
  `<a href>` (the crawl's own rule) is not byte-identical in the directory `netlify.toml` publishes
  (`dist/client` where none is set). An unlinked file is not compared, since a build plugin may
  rewrite one on purpose (Nitro appends to `_headers`). A linked file with no copy at the same path
  is named and not compared: the crawl only writes, so that is the build's layout, not this defect.
  The seed's own `/website` page links `/og-card.png`, so `[11]` compares a real binary on every
  build here, and a build without the filter fails it. With no publish directory it has verified
  nothing: a warning locally, a failure under `--ci`. The gate workflow builds in the step before the
  gate, so CI always has one.

### What `[3]` gained on 2026-10-12 (brief S-VC-U1)

Its planted negatives, green controls and one negative control are in `verify.selftest.mjs` (C18).

- **The superlative half reads the site's declared register (R055).** The arm is chosen by the
  primary subtag of the `<html lang>` `__root` hard-sets, the declaration `[4]` already asserts: `en`
  (so `en-GB` too) or `nl`. Any other language, or none, runs the hype list alone and reports
  `REVIEW register: no arm for lang=<x>`, never a failure; `[4]` is what fails a missing `lang`.
- **Three closed lists and one morphology.** English: `-est` with Unicode word bounds, plus `best`,
  `most`, `least` and `worst`, minus a stop-list of eight measured non-superlatives (`request`,
  `interest`, `honest`, `test`, `digest`, `rest`, `manifest`, `attest`). Dutch: the superlative forms
  measured in the Dutch corpora, `aller...ste`, and the analytic `meest` plus an adjective, while
  ordinals, adjectival `-ste` and the quantifier `meeste` stay out. Hype: the old list's
  non-superlative words plus `prachtig` and `hartverwarmend`, run whatever the arm. The old list's
  context exclusions (`as best`, `best practice(s)`, `best effort`, `best of our knowledge`) carry
  over. A word joins a list by a seed release, like any other line of the checker.
- **Copy, not source.** Each corpus file is parsed with the `typescript` in the `node_modules` at
  the site's root (never one in a directory above it, never a global one), and the arms match JSX
  text, string literals and template text, minus module specifiers, string-literal types and the
  values of `className`, `id`, `key`, `href`, `to`, `src`, `rel`, `type`, `role`, `name` and
  `data-*`. Identifiers, generics and string-literal types are not copy; a string passed as a call
  argument is, since no parse can tell it from a label. With no `typescript` installed the arms read the comment-stripped source, as
  before, and a note says so; the gate workflow runs `npm ci` before the gate, so CI parses.
- **Advisory, always.** Candidates are one `REVIEW` line, per file per arm. One note names the arm,
  the `lang` it came from, the extractor, the corpus by its three roots (`src/content`, `src/routes`
  and `src/components/spine`, `.tsx` and `.ts`) with a per-root count, the strings extracted, and
  each arm's match count; a second note names any file the parser recovered from syntax errors in,
  with the count. The REVIEW line's example greeting is the running arm's own (`"Best wishes"`
  under `en`, `"Beste klant"` under `nl`). The em-dash half and its corpus are unchanged.

### What `[3]`'s em-dash half gained on 2026-10-13 (brief siteseed-emdash)

Its planted negatives and green controls are in `verify.selftest.mjs` (C19).

- **Every form, not four.** The half read U+2014, `&mdash;`, `&#8212;` and `&#x2014;` alone, so a
  leading-zero entity (`&#08212;`), one with no semicolon (`&#8212`, `&mdash`) and a lookalike all
  passed it. It now reads U+2014 and its lookalikes U+2015 (the horizontal bar), U+2E3A and U+2E3B
  (the two- and three-em dash), U+FE31 (the vertical em dash) and U+FE58 (the small em dash),
  literal, and every entity form of the six, case-insensitive: named (`&mdash`, `&horbar`), decimal
  and hex, with any leading zeros and with or without the semicolon. A digit after the number ends
  no match (`&#82120;` is another code point), and an en dash (U+2013) and a hyphen are none of these.
- **The hub seed's rule, less one step.** It is the set `aismith-hub-seed`'s
  `public.site_has_em_dash()` refuses in a site feed's public fields (F2 of the code review of hub
  seed #161). That function NFKC-normalises first; this half does not, because the only two code
  points NFKC folds to U+2014 are U+FE31 and U+FE58 (measured over every code point, Unicode 14.0),
  and both are listed here by name.
- **A FAIL names the forms it found** after the files (`forms: U+FE58, &#08212;`), since a lookalike
  is hard to see in an editor, and the PASS line names what it read. Comments stay exempt (S9.4), and
  the corpus is unchanged.

### What `[3]`'s corpus gained on 2026-10-14 (brief siteseed-voice-json)

Its planted negatives, green controls, scope guard and negative control are in `verify.selftest.mjs` (C20).

- **The string values of `src/content/*.json` are copy (Factory backlog row 1897).** `[3]` read
  `*.tsx` and `*.ts` alone under its three roots, so copy a site moved into JSON left both halves:
  `aismith-site` #95 moved 14 literals out of `site.config.tsx` into
  `src/content/legal-controller.json`, and the check stopped reading them. Both halves now read every
  string value of each JSON file at the top level of `src/content`, at any depth, as the parse gives
  it, so the escape `\u2014` is an em-dash. Keys are lookups and are not read, and a number or a
  boolean is not a string.
- **No parser needed.** The JSON half reads the same with or without `typescript`. A file that does
  not parse is read as its comment-stripped text, keys included, and a note names it.
- **The corpus line names it.** After the three roots' per-root counts the note reads `and the string
  values of src/content/*.json, <n> file(s), <m> string(s)`, at zero where a site has none.
- **The top level only**, as the row names it: a JSON file in a subdirectory of `src/content` stays
  outside the corpus. (Read at any depth since 2026-11-17, below.)

### What `[3]` gained on 2026-11-17 (brief site-seed-voice-and-readme)

Its planted negatives, green controls, scope guard and negative controls are in `verify.selftest.mjs` (C21).

- **Every JSON file under `src/content`, at any depth (Factory backlog N107).** The JSON half took the
  top level of `src/content` alone, so `aismith-site`'s five JSON files under `src/content/hub/`, 460
  strings of rendered copy, were read by neither half. It now walks `src/content` as the `*.tsx` and
  `*.ts` corpus is walked, and the corpus line reads `and the string values of
  src/content/**/*.json, <n> file(s), <m> string(s)`.
- **The Dutch hype words' inflected forms (N076).** Each of the ten closed on a word boundary, so *een
  unieke sfeer* went unreported. Each now takes its `-e` form (`naadloos` as `naadloze`), and
  `wereldklasse`, a noun, takes none. Measured over the copy of `zuidgeluid-site` (`8d7883be`) and
  `sz-site` (`92afb27f`), every form of the ten: `prachtig` 1 and `hartverwarmend` 1 on the first,
  both already matched; `uniek` 1, `unieke` 2 and `onvergetelijke` 1 on the second; no other form and
  no false positive.
- **Four English copy words join the stop-list (N077).** `guest`, `forest` and `harvest` (site seed
  #27's F4) and `suggest` (#31's flag 2), English words ending `-est` that are no superlative, are
  silent beside the eight. The arm's denominator is stated beside it in `verify.mjs`: over the seed
  and `aismith-site` it counted 18 matches with the eight-word list, 9 of them superlative forms and
  none a marketing superlative, and counts 16 with the twelve.
- **The Dutch list on an `en` site (N078).** An `en` site runs the Dutch superlative list beside its
  own arm, so a `beste` in its copy (the bilingual spine, a `*.nl.json`) is a candidate again, under
  `[nl]`. The list is closed and reads nothing in English copy: 0 matches on the seed and on
  `aismith-site`. The English morphology still does not run on an `nl` site, and the arm note names
  the list it added: `plus the nl list and the hype list`.

### What `[3]` gained on 2026-12-13 (brief aw-backlog-site-seed-stop-list-ingest)

Its green controls, plant and negative controls are in `verify.selftest.mjs` (C22).

- **`ingest` joins the English stop-list (site seed #32's Q4).** Once `[3]` read JSON at any depth,
  `aismith-site`'s `src/content/hub/reveal-block-texts.en.json` surfaced `ingest`, a verb ending
  `-est` that is no superlative. It is now silent beside the twelve. The arm's denominator, re-taken
  in `verify.mjs` over the seed (`e8b9be4c`) and `aismith-site` (`74d8984b`), reads 18 matches with
  the eight-word list and 16 with the twelve, as before, and 15 with the thirteen, 9 of them
  superlative forms and none a marketing superlative.

### What `[3]` gained on 2026-12-13 (brief aw-backlog-site-seed-nl-json-arm)

Its green controls, plants, scope guard, regression guard and negative control are in
`verify.selftest.mjs` (C23).

- **A JSON file named `*.<lang>.json` is read under that language's arm (site seed #32's Q5).** The
  superlative half ran the site's arm over every file, so on an `en` site the English morphology read
  `aismith-site`'s two `*.nl.json` and surfaced their Dutch `leest` 3 and `getest` 2 as candidates.
  Where a JSON file under `src/content` is named `*.<lang>.json` and `<lang>`'s primary subtag names
  an arm (`en` or `nl`, so `.nl-BE.json` reads as `nl`), that file runs what a site of that language
  runs: a `.nl.json` the Dutch list and the hype list and never the English morphology, a `.en.json`
  the `en` arm, the Dutch list beside it and the hype list. Every other file runs the site's arm as
  before, and so does a JSON file whose `<lang>` names no arm (`.de.json`). The em-dash half is
  unchanged.
- **A note names each such file and its arm**: `voice arm by file name: <n> JSON file(s) named
  *.<lang>.json read under that language's arm: <path> (<lang>), ...`. The arm note's match counts
  add any arm a file ran that the site does not (an `nl` site with a `.en.json` reads `matches: nl
  <a>, hype <b>, en <c>`).
- **The arm's denominator, re-taken** in `verify.mjs` over the seed (`e5178be1`) and `aismith-site`
  (`74d8984b`): with the stop-list emptied the morphology finds 65 where it found 71, the two
  `*.nl.json` no longer giving it `leest` 3, `getest` 2 and the Dutch `test` 1; with the thirteen it
  reads 10, 9 of them superlative forms and none a marketing superlative, the other 1 `onRequest`.

## Release history

Newest first, each entry headed by the pull request that merged it. **A site pins the seed by sha**:
the full 40-character sha of a merge commit on `main`, in its `SEED_REF` and its charter's
` ```seed ` block. The seed has no version number, no tag and no `.seed-version`, and nothing is
stamped at merge (ruled 2026-11-17, Factory backlog N106, option (a)). The six entries merged before
that ruling also name their merge commit; `git log --oneline --grep '(#<n>)' main` gives any entry's.

### #36 (2027-01-01: the header's logo can lead to the home page of the page's own language)

One spine file moves, `src/components/spine/chrome.tsx`. `SiteHeader` takes an optional `homeHref`,
the address its logo leads to, and it is `/` where a site passes none, so a site with one language
renders what it rendered. Asked for by `aismith-site`, which gets its Dutch under `/nl/` with English
at the root. The Factory's embed of this file in `as-site-seed-spine.md` and the `SiteHeader` row of
`as-site-spine-standard.md` do not have the prop yet: that fold is the Factory's.

### #35 (2026-12-13, brief aw-backlog-site-seed-nl-json-arm: a JSON file named `*.<lang>.json` is read under that language's arm)

No spine file, no embed and no site-contract file moves; each site takes the checker at its next pin
move. Measured on this run, each tree's `src/` read alone: `aismith-site` (`74d8984b`) reads `en` 5
where it read 10, `leest` 3 and `getest` 2 leaving its REVIEW line and `least`, `onRequest` and
`closest` staying in it, `nl` 0 and `hype` 0 as before, and a new note names its four `*.<lang>.json`
files and their arms; the seed (`e5178be1`) reads `en` 5 as before and prints no such note, holding no
JSON. Every line that moves is REVIEW or a note, so no site goes red on `[3]` when it takes this release.

- **Factory backlog row *The site seed's [3] reads a JSON file named *.nl.json with the English arm*
  (site seed #32's Q5)**, `[3]` as above (C23).

### #34 (2026-12-13, brief aw-backlog-site-seed-stop-list-ingest: `ingest` joins `[3]`'s English stop-list)

No spine file, no embed and no site-contract file moves; each site takes the checker at its next pin
move. Measured on this run, each tree's `src/` read alone: `aismith-site` (`74d8984b`) reads `en` 10
where it read 11, `ingest` leaving its REVIEW line and `least`, `onRequest`, `closest`, `leest` and
`getest` staying in it; the seed reads `en` 5 as before.

- **Factory backlog row *The site seed's English stop-list does not hold ingest* (site seed #32's
  Q4)**, `[3]` as above (C22).

### #33 (2026-12-13, brief aw-backlog-site-seed-readme-lovable: the README's *Before you start* re-taken from its block)

No spine file, no embed, no checker and no site-contract file moves, so no site needs to move its pin
for this release.

- **Factory backlog row *The site seed README's Before you start still names Lovable as the build
  agent* (site seed #32's Q6).** *Before you start: scaffold + Step 0 (read first)* is now the
  Factory's README block in `as-site-seed-instance.md` (v0.11.6, lines 1156 to 1176) word for word,
  21 lines where it held 23. The build is agent-direct, and the section names Lovable once, as
  Lovable Cloud, the backend never to provision, as the block does; the paperclip and paste lines
  leave with the build agent they described.

### #32 (2026-11-17, brief site-seed-voice-and-readme: the `[3]` voice lists, the JSON read at any depth, `SCAFFOLD.md` and `functions/DEPLOY.md` whole)

No spine file, no embed and no site-contract file moves; each site takes the checker at its next pin
move. Measured on this run against each site's `main`, its `src/` read alone: `aismith-site`
(`6a10b904`) reads 8 JSON files and 814 string values where it read 3 and 354, the em-dash half still
passes, and its `en` matches go from 7 to 11: `Guest` and `suggest` leave, and `ingest`
(`src/content/hub/reveal-block-texts.en.json`), `leest` 3 and `getest` 2 (the Dutch of the two
`*.nl.json` under `src/content/hub/`, read by the English morphology) arrive; its `nl` count is 0.
`sz-site` (`92afb27f`) reads `hype` 5 where it read 2 (`unieke` and `onvergetelijke`, in
`feed.snapshot.json`). `zuidgeluid-site` (`8d7883be`), `cafe-josee-site` (`245eff4c`) and this seed
read as before, the seed's note now counting `nl 0`. Every new line is REVIEW, so no site goes red on
`[3]` when it takes this release.

- **Factory backlog N107, N076, N077 and N078**, `[3]` as above (C21).
- **Factory backlog N071.** `SCAFFOLD.md` and `functions/DEPLOY.md` were born truncated at their
  blocks' first nested fence. Each is now its block in the Factory's `as-site-seed-instance.md`
  (v0.11.6) whole, 45 and 41 lines, and `SCAFFOLD.md` no longer names Lovable as the build agent; it
  names Lovable Cloud only as the backend never to provision, as the block does.
- **Factory backlog N106.** This history drops the version it promised and never stamped, and says a
  site pins the seed by sha.

### #31, merged as `c2286ccb` (2026-10-14, brief siteseed-voice-json: `[3]` reads the string values of `src/content/*.json`)

No spine file, no embed and no site-contract file moves; each site takes the checker at its next pin
move. Measured on this run: against `aismith-site` `main` (`57d4c042`) the corpus line adds 3 JSON
files and 250 string values beside the same 49 source files and 1879 extracted strings, the em-dash
half still passes, and one new REVIEW candidate surfaces, `suggest` in
`src/content/hub-film-cues.json`, an `-est` word the closed stop-list does not hold, so `aismith-site`
does not go red when it takes this release. With each of the 14 values #95 moved suffixed with
`newest` in a scratch copy, the en count reads 20 here (6 plus the 14) and 5 under `main`'s checker.
`cafe-josee-site` (`c725d6b5`) holds no JSON in `src/content` and reads as before; `zuidgeluid-site`
and `sz-site` were not read.

- **Factory backlog row 1897, `[3]`'s corpus and JSON copy.** `[3]` reads the string values of
  `src/content/*.json` as copy in both halves, beside the `*.tsx` and `*.ts` corpus, and its corpus
  line names them, with six planted negatives, two green controls, a scope guard and a negative
  control (C20).

### #30, merged as `b277ffed` (2026-10-13, brief siteseed-emdash: the `[3]` em-dash half reads every form)

No spine file, no embed and no site-contract file moves; each site takes the checker at its next pin
move. Measured on this run, the new half finds nothing in `aismith-site` (`2e3fd8ae`, 49 corpus
files) or `cafe-josee-site` (`c725d6b5`, 28), so neither goes red when it takes this release;
`zuidgeluid-site` and `sz-site` were not read.

- **The Factory backlog row on the site seed's em-dash gate.** `[3]`'s em-dash half refuses a
  numeric entity with leading zeros, an entity with no semicolon, and U+2015, U+2E3A, U+2E3B, U+FE31
  and U+FE58, literal and in every entity form, each with a planted negative and with three green
  controls beside them (C19). A FAIL names the forms it found.

### #27, merged as `d196a5de` (2026-10-12, brief S-VC-U1: the `[3]` voice check by declared register)

No spine file, no embed and no site-contract file moves; each site takes the checker at its next pin
move.

- **R055** `[3]`'s superlative check selects an arm by the primary subtag of `__root`'s
  `<html lang>` (`en` or `nl`; otherwise the hype list alone, as REVIEW), matches the copy a
  TypeScript parse extracts rather than the raw source, and states its corpus by name with per-root
  counts. English gets `-est` morphology plus a closed stop-list, Dutch a list, hype words a list,
  and every output stays REVIEW. On this seed it reads `en` from `en-GB` and surfaces `closest` in
  four content files and `Most`, a quantifier, in one, where the old list surfaced nothing.
- **The code review of #27, folded.** A string-literal type is not copy (F1); `typescript` is
  borrowed from the site's root alone, not from a directory above it (F3); the self-test holds the
  three copies of the `<html lang>` expression equal (F5); the note names the syntax errors the
  parser recovered from rather than a throw it never makes (F6); a missing `lang` reads as missing,
  not as `lang=""` (F7); and the REVIEW line's example greeting is the running arm's own (F8).

### #26, merged as `cd2f23d3` (2026-10-12, brief W-tier: the tier icon reads its slot's own ink)

One spine file moves, `src/styles/spine.css`. The Factory re-embeds this release at the next
site-contract cut after 1.8.31, whose number the controller sets at the stamp, and each site takes
it at its re-pin.

- **W-tier** (ruled 2026-10-12 by seat `controller-2026-10-11`, as `AISmithFactory/zuidgeluid-site`
  #57 recommends) Each `.tier-card[data-hue-bar="N"]` block also sets
  `--tier-ink: var(--hue-N-ink, var(--on-dark))`, and `.tier-card .tier-ico` paints
  `var(--tier-ink, var(--on-dark))` where it painted `--on-dark` on every slot. A skin that declares
  `--hue-N-ink` now carries that ink on the icon; one that declares the hue and no ink keeps
  `--on-dark`. `[2]`'s carrier scoring follows `--tier-ink` through the slot's own block, names the
  route in the pair's label, and reads the ground property from the slot itself (`var(--hue-N,` or
  `var(--hue-N)`), so an ink property set first is never taken for it. `verify.selftest.mjs` C17
  holds it: three plants that put `--on-dark` on a light hue go red, two controls stay green.
- **The code review of #26, folded.** A hue carrier slot the markup composes and `[2]` cannot score
  (its hue undeclared, or its block grounding on no `var(--hue-N)`) is named in a note rather than
  skipped with no line, and the note names an ink of the slot's own family the block still reads,
  painted on a ground no pair asserts (F2); this entry names the Factory re-embed (F1).

### #25, merged as `3bd5c28c` (2026-10-11, brief W14: the checker, skins and hue pairs, TanStack routes, the composed-hue resolver, the prerender filter)

No spine file moves. The Factory re-embeds this release at site-contract 1.8.31 (plan job K1) with
W13's, and each site takes it at its resync.

- **R110** `[2]` scores each `[data-skin="x"]:root` block as its own map over the base `:root`, and
  every `--hue-N` pair the skin declares, whatever N.
- **R111** `[5]` derives each route's path by TanStack Router's file convention, not its basename.
- **R063** `[2]` reaches hue grounds composed through a component prop or an inline style, beyond
  `<Section hue>` and `<TierCard hue>`, and its denominator says how many slots each route composed.
- **R109** (seed half) `vite.config.ts` crawls plain page paths only, and the new `[11]` fails a build
  whose published copy of a linked `public/` file differs from the source. Each site that sets
  `crawlLinks` takes the filter at its own resync.
- **The code review of #25, folded.** A hue pair is derived only where its ink and ground are
  declared (F1); `[11]` names a linked file with no copy rather than failing it (F2); the base
  pass's slot note names the map (F4); the R063 line states its markup scope (F5); and the seed's
  `/website` page links `/og-card.png`, the one instance change, so `[11]` has a live denominator (F6).

### #24, merged as `9118d969` (2026-10-11, brief W13: the spine defects and the hue slots)

The Factory re-embeds this release at site-contract 1.8.31 (plan job K1), and each site takes it
at its resync, in that order.

- **R121** `.form-card` fields draw their edge in `--line-input` (falling back to `--text-soft`):
  3.72 against the field and 4.05 against the card on this skin, was 1.27 and 1.38 in `--line`.
- **R122** `.crumb a:hover` reads the crumb's own accent chain, `--accent-text` on the light tones
  (5.42 on `--bg`), where it painted `--accent` (3.81).
- **R123** The gallery lightbox takes `closeLabel`, `prevLabel` and `nextLabel` props, steps through
  the open category's photos by buttons and the arrow keys, and keeps focus inside the dialog.
- **R125** In the open phone menu each `.submenu` is static, shown and indented under its parent.
- **R112** Six hue slots in every hue-keyed family, and `hue` props typed 1 to 6.
- **R120** `data-hue-tint="N"` borrows a hue as a band or tint without grounding or setting inks.
- **R197** `ContactForm`'s honeypot defaults to `honeypot`, the key the `contact` function drops.
- **R221** (seed limb) The root head carries an absolute `og:image` with its type, width, height and
  alt, plus `og:locale` and `twitter:card`, filled from `og` in `site.config`; a placeholder
  `public/og-card.png` says on its face that it is one. `<html lang>` is `en-GB`, the language
  `og:locale` `en_GB` states.
- **The review fold of this release.** `[2]` scores the focused field edge (3.81, 4.15 and 3.19 on
  this skin), the crumb inks on the accent ground (3.81 and 3.09, asserted once a crumb sits
  there), the bare `[data-hue-tint]` form, and carriers and hue families that only `spine.css` or the
  markup carries; its denominator names distinct pairs (16 of 26 assertions). `[4]` checks the
  link-preview card against its bytes and `og:locale` against `lang`. `[10]` reads the cascade
  across the file and asserts display, height and overflow.
