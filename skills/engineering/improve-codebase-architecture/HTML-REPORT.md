# HTML Report Format

The architectural review is rendered as a single self-contained HTML file in the OS temp directory. It has no scripts and loads nothing from the network: styling is the inline `<style>` block below, and every diagram is hand-built from divs and inline SVG, so the report opens offline exactly as written.

## Scaffold

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; img-src data:" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>Architecture review for {{repo name}}</title>
    <style>
      :root {
        --ink: #0f172a; --muted: #64748b; --line: #e2e8f0; --paper: #fafaf9; --card: #ffffff;
        --accent: #059669; --leak: #dc2626; --warn: #b45309; --deep: #0f172a;
      }
      * { box-sizing: border-box; }
      body { margin: 0; background: var(--paper); color: var(--ink); font: 16px/1.5 system-ui, sans-serif; }
      main { max-width: 64rem; margin: 0 auto; padding: 3rem 1.5rem; display: grid; gap: 3rem; }
      h1, h2, h3 { font-family: Georgia, "Times New Roman", serif; line-height: 1.2; margin: 0; }
      ul { margin: 0; padding-left: 1.25rem; }
      .card { background: var(--card); border: 1px solid var(--line); border-radius: 0.5rem; padding: 1.5rem; display: grid; gap: 1rem; }
      .badges { display: flex; flex-wrap: wrap; gap: 0.5rem; }
      .badge { font-size: 0.75rem; padding: 0.125rem 0.625rem; border: 1px solid currentColor; border-radius: 999px; }
      .strong { color: var(--accent); } .exploring { color: var(--warn); } .speculative, .tag { color: var(--muted); }
      .files { font: 0.875rem/1.5 ui-monospace, Menlo, monospace; list-style: none; padding: 0; }
      .before-after { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }
      @media (max-width: 640px) { .before-after { grid-template-columns: 1fr; } }
      .diagram { border: 1px solid var(--line); border-radius: 0.5rem; padding: 1rem; min-height: 320px; }
      .label { font-size: 0.75rem; text-transform: uppercase; letter-spacing: 0.05em; }
      .module { border: 1px solid var(--ink); border-radius: 0.25rem; padding: 0.5rem; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); color: #fff; border: 3px solid var(--deep); }
      .faded { opacity: 0.35; }
      .band { height: 3rem; border-left: 4px solid var(--ink); background: #f1f5f9; padding: 0.75rem; }
      .adr { background: #fffbeb; border: 1px solid #fde68a; border-radius: 0.25rem; padding: 0.5rem 0.75rem; }
      svg.graph { width: 100%; height: auto; display: block; }
      .graph rect { fill: var(--card); stroke: var(--ink); }
      .graph text { font: 11px system-ui, sans-serif; fill: var(--ink); text-anchor: middle; dominant-baseline: middle; }
      .graph .deep rect { fill: var(--deep); stroke-width: 3; }
      .graph .deep text { fill: #fff; }
      .edge { stroke: var(--muted); stroke-width: 1.5; fill: none; }
      .edge.leak { stroke: var(--leak); stroke-width: 2; }
      .seam { stroke-dasharray: 4 4; }
    </style>
  </head>
  <body>
    <svg width="0" height="0" style="position: absolute" aria-hidden="true">
      <defs>
        <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M0,0 L10,5 L0,10 z" fill="#64748b" />
        </marker>
        <marker id="arrow-leak" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M0,0 L10,5 L0,10 z" fill="#dc2626" />
        </marker>
      </defs>
    </svg>
    <main>
      <header>...</header>
      <section id="candidates">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

Keep the `Content-Security-Policy` line. It makes the browser refuse every script and every network load, so nothing in the report runs code or calls out, even if a name copied from the codebase turns out to contain markup. Don't add a `<script>`, a web font, or any `http` URL: the policy blocks them and the page would break.

Escape `<`, `>`, and `&` in every name and snippet taken from the codebase (`&lt;`, `&gt;`, `&amp;`), in HTML and in SVG `<text>` alike. They are data to show, not markup.

## Header

Repo name, date, and a compact legend: solid box = module, dashed line = seam, red arrow = leakage, thick dark box = deep module. No introduction paragraph. Straight into the candidates.

## Candidate card

The diagrams carry the weight. Prose is sparse, plain, and uses the glossary terms (from the `/codebase-design` skill) without ceremony.

Each candidate is one `<article class="card">`:

- **Title**: short, names the deepening (e.g. "Collapse the Order intake pipeline").
- **Badge row** (`.badges`): recommendation strength as a `.badge` (`.strong` for Strong, `.exploring` for Worth exploring, `.speculative` for Speculative), plus a `.badge.tag` for the dependency category (`in-process`, `local-substitutable`, `ports & adapters`, `mock`).
- **Files**: monospaced list, `<ul class="files">`.
- **Before / After diagram**: the centrepiece. Two `.diagram` columns inside `.before-after`. See patterns below.
- **Problem**: one sentence. What hurts.
- **Solution**: one sentence. What changes.
- **Wins**: bullets, ≤6 words each. e.g. "Tests hit one interface", "Pricing logic stops leaking", "Delete 4 shallow wrappers".
- **ADR callout** (if applicable): one line in an `.adr` box.

No paragraphs of explanation. If the diagram needs a paragraph to be understood, redraw the diagram.

## Diagram patterns

Pick the pattern that fits the candidate. Mix them. Don't make every diagram look the same. Variety is part of the point.

### Boxes-and-arrows SVG (the workhorse for dependencies / call flow)

Use one inline `<svg class="graph">` when the point is "X calls Y calls Z, and look at the mess." Lay it out by hand on a `viewBox` grid: a `<rect>` plus `<text>` per module, a `<line>` or `<path>` per call. Keep it small (four to seven boxes, one direction of flow) so the layout stays legible; split a bigger graph into two diagrams rather than crowding one. Mark leakage with `class="edge leak"` and `marker-end="url(#arrow-leak)"`, a seam with `class="edge seam"`, and the deep module by wrapping its box in `<g class="deep">`.

```html
<div class="diagram">
  <svg class="graph" viewBox="0 0 440 160" role="img" aria-label="Before: OrderHandler reaches PricingClient through OrderRepo">
    <rect x="10" y="20" width="120" height="36" rx="4" /><text x="70" y="38">OrderHandler</text>
    <rect x="160" y="20" width="120" height="36" rx="4" /><text x="220" y="38">OrderValidator</text>
    <rect x="160" y="100" width="120" height="36" rx="4" /><text x="220" y="118">OrderRepo</text>
    <rect x="310" y="100" width="120" height="36" rx="4" /><text x="370" y="118">PricingClient</text>
    <line class="edge" x1="130" y1="38" x2="158" y2="38" marker-end="url(#arrow)" />
    <line class="edge" x1="220" y1="56" x2="220" y2="98" marker-end="url(#arrow)" />
    <line class="edge leak" x1="280" y1="118" x2="308" y2="118" marker-end="url(#arrow-leak)" />
  </svg>
</div>
```

For "before: 6 round-trips; after: 1," draw it as a sequence: each participant a column with a dashed vertical lifeline, each call a horizontal arrow down the page.

### Hand-built boxes (when the after diagram needs weight)

Modules as `.module` `<div>`s with borders and labels, nested with CSS grid or flexbox. Reach for this when you want the "after" diagram to feel like one thick-bordered `.deep` module with `.faded` internals, which reads better as boxes than as an SVG graph.

### Cross-section (good for layered shallowness)

Stack horizontal `.band`s to show layers a call passes through. Before: 6 thin layers each doing nothing. After: 1 thick band labelled with the consolidated responsibility.

### Mass diagram (good for "interface as wide as implementation")

Two rectangles per module: one for interface surface area, one for implementation. Before: interface rectangle is nearly as tall as the implementation rectangle (shallow). After: interface rectangle is short, implementation rectangle is tall (deep).

### Call-graph collapse

Before: a tree of function calls rendered as nested boxes. After: the same tree collapsed into one box, with the now-internal calls shown `.faded` inside it.

## Style guidance

- Lean editorial, not corporate-dashboard. Generous whitespace. Headings take the serif the scaffold sets.
- Colour sparingly: the one accent (emerald) plus red for leakage and amber for warnings. Reuse the `:root` colours rather than adding new ones.
- Keep diagrams ~320px tall so before/after sits comfortably side by side without scrolling.
- Use `.label` for module labels inside HTML diagrams, so they read as schematic, not as UI.
- Extend the `<style>` block when a diagram needs a rule the scaffold lacks; keep it in that one block, never in a stylesheet or font from a URL.
- The report is static: no scripts, no app code, no interactivity. CSS transitions and animations are fine.

## Top recommendation section

One larger card. Candidate name, one sentence on why, anchor link to its card. That's it.

## Tone

Plain English, concise, but the architectural nouns and verbs come straight from the `/codebase-design` skill. Concision is not an excuse to drift.

**Use exactly:** module, interface, implementation, depth, deep, shallow, seam, adapter, leverage, locality.

**Never substitute:** component, service, unit (for module) · API, signature (for interface) · boundary (for seam) · layer, wrapper (for module, when you mean module).

**Phrasings that fit the style:**

- "Order intake module is shallow: interface nearly matches the implementation."
- "Pricing leaks across the seam."
- "Deepen: one interface, one place to test."
- "Two adapters justify the seam: HTTP in prod, in-memory in tests."

**Wins bullets** name the gain in glossary terms: *"locality: bugs concentrate in one module"*, *"leverage: one interface, N call sites"*, *"interface shrinks; implementation absorbs the wrappers"*. Don't write *"easier to maintain"* or *"cleaner code"*, because those terms aren't in the glossary and don't earn their place.

No hedging, no throat-clearing, no "it's worth noting that…". If a sentence could be a bullet, make it a bullet. If a bullet could be cut, cut it. If a term isn't in the `/codebase-design` glossary, reach for one that is before inventing a new one.
