# Interactive HTML / CSS / SVG UI Patterns

Follow these rules whenever creating an HTML/CSS graphical explanation inside
Antigravity. They ensure crisp rendering in both light and dark themes, narrow
mobile screens (`~360px`), desktop panes, and both LTR and RTL layouts.

## 1. Non-Negotiable Antigravity Rules

1. **Create via `write_file`** in the conversation artifact directory
   (`<appDataDir>\brain\<conversation-id>\`), with:
   ```json
   {
     "UserFacing": true,
     "RequestFeedback": false,
     "Summary": "Concise multi-line description of what this interactive visual explains."
   }
   ```
2. **Only allowlisted external script:** All external CDNs are blocked by CSP
   except:
   ```html
   <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
   ```
   Do **not** load Google Fonts, Font Awesome, D3, Chart.js, Mermaid CDN, or
   external images. Draw diagrams with clean inline **SVG**, **HTML/CSS flex &
   grid**, or **`<canvas>`**.
3. **Semantic theme tokens only:**
   - Surfaces: `bg-[var(--background)]`, `bg-[var(--content)]`, `bg-[var(--card)]`, `bg-[var(--sidebar)]`
   - Borders: `border-[var(--border)]`, `border-[var(--card-border)]`
   - Text: `text-[var(--foreground)]`, `text-[var(--muted-foreground)]`, `text-[var(--placeholder)]`, `text-[var(--code-foreground)]`
   - Accents/Status: `--primary`, `--primary-foreground`, `--secondary`, `--secondary-foreground`, `--accent`, `--link`, `--success`, `--warning`, `--error`
   - Series/Groups: `--chart-1` through `--chart-6`
   - **Never** hardcode `bg-slate-900`, `bg-white`, `text-white`, `text-gray-900`,
     or raw hex colors for surfaces/text (except subtle opacity accents if
     needed).
   - **Never** declare local color fallbacks on `:root`.
   - **Never** reference `var(--vscode-*)` or `var(--app-*)`.
4. **Typography & Sizing:**
   - Minimum text size: `12px` (`text-xs`), including SVG `<text font-size="12">`.
   - Do not override `font-family` globally (the host injects clean UI fonts).
   - Inline `<agent-embed>` target height: **`<= 450px`**, **zero** `h-screen`,
     `min-h-screen`, `100vh`, or `height: 100%` on top-level containers, **zero**
     `height` attribute on `<agent-embed>`, **zero** nested `overflow-y-auto`
     scroll containers.
   - If the graphic needs tabs + search + filters + wide tables + detail panel,
     make it a **standalone artifact** (no `<agent-embed>`, link the file).
5. **Canvas theme sync (only if using `<canvas>`):**
   Read computed CSS variables via `getComputedStyle(document.documentElement)`
   and re-run your draw routine on `window.addEventListener('themechange', draw)`.
   (Inline SVG automatically adapts via CSS `var(...)`!)

## 2. Multilingual & RTL/BiDi Rules

When the user asks in a right-to-left (RTL) language:

- Set `dir="rtl"` and the matching `lang` attribute on `<html>` or the root
  wrapper.
- Keep technical terms, protocols, IPs, ports, CLI flags, code snippets, file
  paths, and URLs wrapped with `dir="ltr"` and `inline-block` or `font-mono`
  so characters never flip order:
  ```html
  <span dir="ltr" class="font-mono text-[var(--code-foreground)]">192.168.1.10 -> 8.8.8.8 (UDP/53)</span>
  ```
- Inside SVG diagrams:
  - Prefer centered text (`text-anchor="middle"`) for short single-language node
    titles (1-3 words).
  - Put technical subtitles (e.g., `Router (L3)`, `TCP/443`, `GET /api`) on a
    separate `<text>` line with `direction="ltr"` or `unicode-bidi="isolate"`.
  - Give node boxes generous vertical padding (at least `height="52"` for a
    2-line node) so tall scripts and descenders never clip.
- Use concise, natural wording in the target language rather than literal
  word-for-word translations.

## 3. Inline Compact Widget Blueprint (`<= 450px`)

Use this **flush inline** layout (transparent body, NO outer card border, at
most ONE compact control row). For RTL replies, switch `dir="rtl"` and translate
visible labels:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <script src="https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js"></script>
</head>
<body class="bg-transparent text-[var(--foreground)] antialiased p-0 m-0">
  <div class="py-2 space-y-3 min-w-0">
    <!-- Single compact control row (mode toggle OR stepper) -->
    <div class="flex flex-wrap items-center justify-between gap-2 pb-2 border-b border-[var(--card-border)] text-xs">
      <div class="flex items-center gap-1.5" role="tablist" aria-label="View mode">
        <button data-mode="lan" class="mode-btn px-2.5 py-1 rounded-md border border-[var(--border)] bg-[var(--primary)] text-[var(--primary-foreground)] font-medium">Local Network (LAN)</button>
        <button data-mode="wan" class="mode-btn px-2.5 py-1 rounded-md border border-[var(--border)] bg-[var(--card)] text-[var(--muted-foreground)]">Internet Path (WAN)</button>
      </div>
      <span id="hint" class="text-[var(--muted-foreground)]">Click any node to inspect</span>
    </div>

    <!-- Responsive SVG diagram container -->
    <div class="w-full overflow-x-auto">
      <svg id="diagram" viewBox="0 0 640 220" class="w-full min-w-[480px] h-auto block" role="img" aria-label="Network topology diagram">
        <defs>
          <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--muted-foreground)" />
          </marker>
        </defs>
        <!-- Nodes and labeled directed edges rendered or toggled via JS -->
      </svg>
    </div>

    <!-- Compact detail bar updated on node click / step -->
    <div id="detail" class="pt-2 border-t border-[var(--card-border)] text-xs text-[var(--muted-foreground)] flex flex-wrap items-center gap-2">
      <strong id="detail-title" class="text-[var(--foreground)]">Select a node</strong>
      <span id="detail-body">Its role, layer, and connection details appear here.</span>
    </div>
  </div>
</body>
</html>
```

## 4. Standalone Full-Page Artifact Blueprint (`> 450px`)

Use this for rich multi-view explanations (e.g., full project architecture +
dependency graph + sequence flow + glossary + verified file citations):

- `<body class="bg-[var(--background)] text-[var(--foreground)] antialiased m-0 p-4 sm:p-6">`
- Wrap logical panels in `bg-[var(--card)] border border-[var(--border)] rounded-xl p-4`.
- Provide **horizontal scrollable tab strip** (`overflow-x-auto whitespace-nowrap`)
  on narrow screens (`< 640px`).
- Support interactive exploration that genuinely deepens understanding:
  - **Clickable nodes** highlighting incoming/outgoing edges and dimming
    unrelated nodes.
  - **Step-by-step packet/request simulator** (Previous / Next / Auto-play
    buttons) animating a traveling dot or pulsing edge + explaining the exact
    layer/protocol/function at each hop.
  - **Comparison toggle** (e.g., `OSI vs TCP/IP`, `Actual Repo vs Recommended`,
    `Sync vs Async`).
  - **Source provenance badges** linking each finding to its verified source
    domain or exact `path:line` citation.
- On `< 640px`, stack master/detail cleanly or open a collapsible detail banner
  above/below the diagram instead of burying it far off-screen.

## 5. High-Signal SVG Diagram Craft

- **Every edge has a label** (protocol, port, HTTP route, function call, or
  data payload) placed on a small `bg` pill (`<rect fill="var(--card)" rx="4">`)
  so lines never cross through text.
- **Color encodes meaning, not rainbow noise:** use `--chart-1..6` consistently
  for categories (e.g., client/host, switching/L2, routing/L3, external/cloud,
  storage/DB) and include a compact legend row.
- **Directional arrowheads** via `<marker>` showing exact request vs. response
  or bidirectional paths (solid line = data flow, dashed line = control/DNS/async
  event).
- **Accessible interaction:** give clickable `<g>` nodes `role="button"`,
  `tabindex="0"`, `cursor-pointer`, keyboard `Enter`/`Space` handling, and clear
  hover/selected stroke highlights (`stroke="var(--primary)" stroke-width="2.5"`).
- **Avoid visual spaghetti:** aim for 5–9 nodes per view; if a project has 25
  modules, group them by layer/domain or split across interactive tabs/views.
- **Optional pure-HTML/CSS fallback:** if the user asks for a portable `.html`
  saved inside their project repo (outside Antigravity's viewer), use standard
  embedded `<style>` CSS variables with `@media (prefers-color-scheme: dark)`
  instead of relying on host-injected tokens or the Antigravity gstatic script.
