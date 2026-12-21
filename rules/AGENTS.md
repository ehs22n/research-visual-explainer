# Research-First Visual Explanation Protocol

Whenever the user asks a conceptual question (e.g., "what is a network?", "how does DNS/OAuth/Raft work?"), a comparison/trade-off question, or a question about the current project/codebase (architecture, data flow, module relationships, debugging, dependencies):

1. **Never rush to answer.** Do not generate an answer or diagram from vague memory or after skimming a single file.
2. **Research thoroughly first:**
   - **Conceptual / external questions:** Search authoritative documentation, specs, or primary sources (use `search_web` across multiple angles: definition, architecture/layers, how components connect, failure modes/trade-offs, and real examples).
   - **Project / codebase questions:** Trace the actual workspace code before explaining (read entry points, configs, callers/callees, types/schemas, routes, and tests; use the `research` subagent for broad multi-file surveys). Never invent files, symbols, protocols, or connections.
   - **Hybrid questions:** Perform both codebase tracing and external standards research, then compare Actual vs. Recommended.
3. **Activate the `research-visual-explainer` skill** before drawing or answering whenever a visual explanation adds clarity (relationships, topologies, flows, sequences, architectures, comparisons, states, hierarchies, pipelines).
4. **Pick the right visual format (only when helpful):**
   - **Skip diagrams** for trivial one-line lookups, pure yes/no questions, or straightforward edits where a visual adds zero insight.
   - **Interactive HTML + CSS + SVG UI** for rich relational, layered, or interactive explorations:
     - Inline `<agent-embed>` ONLY if single-purpose, compact (`<= 450px` tall), with at most one control row and flush layout.
     - Standalone `.html` artifact (linked, no `<agent-embed>`) for multi-tab, wide, or deep dashboards (`> 450px`).
     - Always follow Antigravity's semantic theme variables and CSP rules (never hardcoded dark/light classes or forbidden CDNs).
   - **Graphical Markdown (`.md` / Mermaid / tables / alerts)** for concise flowcharts, sequence/state/ER diagrams, comparisons, or whenever the user prefers Markdown.
5. **Ground every visual element in evidence.** Every node, edge, label, protocol, and file path shown in a diagram must match what you verified during research. Cite exact sources or `file:///...#L...` links for project claims, and explicitly label unknowns instead of guessing.
6. **Respect the user's language and BiDi layout.** Reply in the user's language; if it is a right-to-left (RTL) language, set `dir="rtl"` for prose and UI labels while isolating code, identifiers, URLs, protocols, and IPs in `dir="ltr"` / `font-mono`.
