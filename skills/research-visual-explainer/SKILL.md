---
name: research-visual-explainer
description: >-
  Use this skill whenever the user asks a conceptual, technical, architectural,
  comparison, or project/codebase question (in English or any other language)
  such as "what is a network?", "how does X work?", "explain this project's
  architecture", "research this first", or requests a graphical/UI/HTML/CSS/
  Markdown explanation. Enforces a thorough, unhurried research-first workflow
  before building an accurate interactive HTML/CSS/SVG UI or graphical Markdown
  (Mermaid/tables) visualization.
---

# Research & Visual Explainer

A disciplined, **never-rush** workflow for turning complex concepts and real
project codebases into verified, crystal-clear visual explanations (interactive
HTML/CSS/SVG UIs or graphical Markdown).

## Core Principles

1. **Research before you explain or draw.** Never jump straight from the user's
   prompt to a diagram or prose summary based on intuition or a single skim.
2. **Never fabricate diagram elements.** Every node, arrow, protocol, layer,
   file path, function, and relationship in your visual must come from verified
   research or real files read in the current session.
3. **Visuals only when they clarify.** If a diagram reveals structure, flow,
   topology, connections, states, or comparisons better than prose, draw it. If
   the question is a trivial lookup (e.g., a single CLI flag or yes/no fact),
   answer concisely without forcing a diagram.
4. **Teach interactively, don't just decorate.** In HTML UIs, let the user
   inspect nodes, toggle views/layers, or step through a flow so the graphic
   actually answers "how do these parts connect?"
5. **Match the user's language and direction.** Reply in the user's language; for
   RTL prompts, use `dir="rtl"` for prose and UI labels while keeping code,
   protocols, IPs, ports, paths, and identifiers in `dir="ltr"` / `font-mono`.

---

## Step-by-Step Workflow

### Phase 0: Classify the Request

Determine which category applies before choosing tools:

| Category | Examples | Primary Research Source |
| :--- | :--- | :--- |
| **Conceptual / General** | "What is a network?", "How does DNS work?" | Authoritative web docs, RFCs/specs, official guides (`search_web`) |
| **Project / Codebase** | "How does auth work in this repo?", "Explain this project's structure" | Actual repository files, configs, routes, callers/callees, tests (`read_file`, search, or `research` subagent) |
| **Hybrid / Audit** | "Is our caching layer following best practices?", "Does this match the spec?" | Both real codebase tracing AND external standards research |
| **Trivial / Atomic** | "What port is SSH?", "Is `foo.ts` deleted?" | Quick verification → concise text answer (skip diagram unless asked) |

Also note any **explicit format preference** from the user (e.g., "HTML",
"UI", "CSS", "Markdown", "`.md`", "Mermaid", "inline", or "standalone").

---

### Phase 1: Deep Research (Mandatory — Do Not Rush)

Open [research-checklist.md](./references/research-checklist.md) and complete
every relevant check for your category before writing a single line of HTML,
CSS, or Mermaid:

1. **Conceptual / General topics:**
   - Run multiple targeted `search_web` queries covering distinct angles:
     - Core definition & mental model (authoritative source).
     - Components, layers, or topology (how pieces actually connect).
     - End-to-end runtime flow (e.g., what happens step by step when a packet
       or request travels from sender to receiver).
     - Real-world variants/trade-offs (e.g., LAN vs. WAN vs. Internet; switch
       vs. router; star vs. mesh).
     - Common misconceptions or edge cases.
   - Cross-verify conflicting facts across at least two reputable sources.
2. **Project / Codebase topics:**
   - Map the directory layout and key manifests first (`package.json`,
     `pyproject.toml`, `go.mod`, `Cargo.toml`, `pubspec.yaml`, etc.).
   - Read entry points, routers, controllers/services, data models/schemas,
     configuration/env wiring, error handling, and relevant tests.
   - Trace **both directions**: upstream callers and downstream dependencies.
   - For large repos (many directories/files), delegate a broad read-only
     survey to the `research` subagent, then verify critical paths yourself.
   - Record exact `path:line` evidence for every component and edge.
3. **Hybrid topics:**
   - Finish both tracks independently, then explicitly list matches, gaps, and
     deviations between the actual repo and the authoritative standard.
4. **Anti-Rushing Gate:** Do not proceed to Phase 2 until you can explain:
   - What the main components are.
   - How each component connects to the next (exact edge direction & label).
   - At least one concrete end-to-end flow from start to finish.
   - Which facts are verified vs. unknown/assumed (label unknowns explicitly).

---

### Phase 2: Build Evidence Map & Choose Visual Format

#### 2A. Evidence Map (Internal Blueprint)

Before authoring any graphic, list briefly in your reasoning:
- **Nodes:** Each entity with its verified role and source/file link.
- **Edges:** `A --[label / protocol / call / data]--> B` (never unlabeled mystery arrows).
- **Flow Steps:** Ordered sequence for any animated or step-by-step walkthrough.
- **Open Gaps / Caveats:** Anything not confirmed by sources or code.

#### 2B. Format Decision Matrix

Always honor an explicit user request first. Otherwise choose:

| Situation | Best Format | Delivery |
| :--- | :--- | :--- |
| Trivial lookup, yes/no, small fact | Plain concise text | Direct reply |
| Quick flow, hierarchy, sequence, ER schema, state machine, or user asked for `.md` | **Graphical Markdown** (Mermaid + table + callouts) | Inline response or standalone `.md` artifact |
| Single focused interactive diagram (e.g., clickable network topology, packet-hop stepper, layer toggle) fitting `<= 450px` tall with at most 1 compact control row | **Inline HTML/CSS/SVG Widget** | `.html` artifact (`UserFacing: true, RequestFeedback: false`) + `<agent-embed>` |
| Multi-tab explorer, wide architecture map, project dependency browser, comparison dashboard, or > 450px tall | **Standalone HTML/CSS/SVG Artifact** | `.html` artifact (`UserFacing: true, RequestFeedback: false`), linked in chat (no `<agent-embed>`) |
| Deep technical report combining narrative + multiple diagrams + citations | **Markdown Report Artifact** (+ optional inline HTML widget) | `.md` artifact (or `.md` + `.html`) |

> [!TIP]
> If the user asks "what is a network?" or asks to see how components connect
> via UI, prefer an **interactive HTML/CSS/SVG diagram** where clicking nodes
> or stepping through data transmission highlights the exact path and explains
> each connection. See
> [example-network-explainer.md](./references/example-network-explainer.md).

---

### Phase 3: Design & Build the Visual

Read the matching reference guide before generating the output:

- **For HTML / CSS / SVG UI:** read [html-ui-patterns.md](./references/html-ui-patterns.md)
  - Create the `.html` file in the conversation artifact directory using your
    native file-creation tool (`write_file`) with
    `ArtifactMetadata: { UserFacing: true, RequestFeedback: false, Summary: "..." }`.
  - Follow the `generative_ui` contract: allowlisted Tailwind script
    (`https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js`), semantic
    theme variables (`--card`, `--foreground`, `--primary`, `--chart-1..6`, etc.),
    no hardcoded dark/light utility classes, no local `:root` color fallbacks,
    no `h-screen`/`100vh`/`height: 100%` on inline widgets, minimum `12px` text
    (including SVG `<text>`), responsive down to `~360px`.
  - For **inline embeds**, keep `<body class="bg-transparent ... p-0 m-0">`, no
    outer card box, no nested `overflow-y-auto`, total height `<= 450px`, at most
    one compact control row.
  - For **standalone artifacts**, use `bg-[var(--background)]` with clean
    `bg-[var(--card)] border border-[var(--border)]` sections and rich
    interactivity (node details, view/topology tabs, flow stepper, filters).
  - Match the user's language; for RTL UIs, set `dir="rtl"` on the container and
    wrap technical tokens (`TCP/IP`, `DNS`, `192.168.1.1`, file paths, HTTP
    verbs) inside `<span dir="ltr" class="font-mono">...</span>` or `<code>`
    with `dir="ltr"`.
- **For Markdown / Mermaid:** read [markdown-visual-patterns.md](./references/markdown-visual-patterns.md)
  - Use only supported Mermaid diagram types (`flowchart`, `sequenceDiagram`,
    `stateDiagram-v2`, `classDiagram`, `erDiagram`, `xychart-beta`).
  - Quote labels containing parentheses, brackets, colons, slashes, or non-ASCII
    punctuation; avoid raw HTML tags inside Mermaid labels.
  - Pair diagrams with a tight summary table, key takeaways, and verified
    source URLs or `file:///path#L10-L20` links for project files.

---

### Phase 4: Verify Before Responding

Run this final audit before sending your answer:

1. **Accuracy & grounding:** Every node, edge, label, statistic, and claim
   matches Phase 1 research. No invented files, symbols, or unsupported claims.
2. **HTML safety & layout (if HTML generated):**
   - Only allowlisted Tailwind CDN (no other external CDNs/fonts/icons).
   - Zero hardcoded `bg-slate-900`, `text-white`, `#111`, etc. that break theme
     switching; semantic CSS vars used throughout.
   - No local `:root` color fallback declarations or `var(--vscode-*)`.
   - Inline embed: `<= 450px` tall, no `h-screen`/`min-h-screen`/`100vh`/`height: 100%`,
     no `height` attribute on `<agent-embed>`, flush transparent body, no nested
     vertical scroll boxes.
   - BiDi/RTL (when applicable): `dir="rtl"` set for RTL languages; all
     code/IP/protocol/path tokens wrapped with `dir="ltr"`.
   - Minimum text size `12px` (`text-xs`), readable SVG labels on narrow screens.
   - JS is clean and balanced (double-check quotes, brackets, event bindings).
3. **Mermaid safety (if `.md` / Mermaid generated):**
   - Supported diagram type only.
   - Special characters/punctuation in labels properly quoted.
   - No HTML tags inside Mermaid labels.
4. **Concise accompanying chat message:**
   - Do **not** dump the exact same full explanation twice in prose AND inside
     the widget/artifact.
   - If inline widget: give a crisp, research-grounded synthesis + the
     `<agent-embed>` tag + source citations/file links.
   - If standalone artifact: link the artifact clearly, summarize the key
     findings and open questions/caveats in a few tight bullets.
   - Offer a quick follow-up path (e.g., drilling deeper into a layer, tracing a
     specific file, or switching between HTML UI and Markdown).
