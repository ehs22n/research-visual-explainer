# Research & Visual Explainer

A Google Antigravity plugin that enforces a **research-first, never-rush** workflow and explains complex concepts, architectures, and project relationships visually using interactive HTML/CSS/SVG UIs or graphical Markdown (Mermaid diagrams, tables, and callouts).

![Research & Visual Explainer preview showing a researched answer and interactive network topology UI](./assets/usage-preview.png)

> **Full Guide:** See [docs/USAGE.md](./docs/USAGE.md) for detailed usage examples, format controls, troubleshooting, and workflow internals.

## Installation

### Option 1: Using the Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/ehs22n/research-visual-explainer
```

Verify installation:

```bash
agy plugin list
```

### Option 2: Manual Global Install

**Windows (PowerShell):**

```powershell
git clone https://github.com/ehs22n/research-visual-explainer.git "$env:USERPROFILE\.gemini\config\plugins\research-visual-explainer"
```

**macOS / Linux:**

```bash
git clone https://github.com/ehs22n/research-visual-explainer.git ~/.gemini/config/plugins/research-visual-explainer
```

### Option 3: Project-Scoped (Team Share)

Place the folder inside a project repository so every contributor gets it automatically:

```text
<project-root>/.agents/plugins/research-visual-explainer/
```

## Quick Start

Once installed, the plugin's always-on rule (`rules/AGENTS.md`) activates automatically — no slash commands needed:

- **Conceptual question:** *"What is a network? Show with a UI how devices connect."*
- **Project question:** *"Trace the authentication flow between the frontend and database in this repo and explain it visually."*
- **Markdown preference:** *"Research microservices architecture and explain it with a Mermaid diagram and comparison table in Markdown."*
- **Trivial question:** *"What command checks the Node.js version?"* → Answers concisely with no unnecessary diagram.

For complete usage details, see [docs/USAGE.md](./docs/USAGE.md).

## How It Works

1. **Always-on rule (`rules/AGENTS.md`)** reminds the agent to never rush conceptual, architectural, comparison, or project questions and to research thoroughly before answering or drawing.
2. **Progressive skill (`skills/research-visual-explainer/SKILL.md`)** runs a 5-phase workflow:
   - **Phase 0 — Classify:** Conceptual, project/codebase, hybrid/audit, or trivial lookup.
   - **Phase 1 — Deep Research:** Authoritative sources for general topics; real file reads, call-graph tracing, and tests for codebases.
   - **Phase 2 — Evidence Map & Format Selection:** Verify every node and arrow, then choose plain text, graphical Markdown/Mermaid, inline interactive HTML/CSS/SVG (`<= 450px`), or a standalone HTML artifact (`> 450px`).
   - **Phase 3 — Build Visual:** Uses Antigravity semantic theme tokens, responsive layouts, accessibility, and RTL/BiDi support when replying in RTL languages.
   - **Phase 4 — Verify:** Audits factual grounding, HTML/CSS safety, Mermaid syntax, and concise accompanying chat prose.

## What's Inside

```text
research-visual-explainer/
├── plugin.json
├── README.md
├── CHANGELOG.md
├── LICENSE                     # MIT + NO CLAUDE (MITNC-1.0)
├── docs/
│   └── USAGE.md                # Full installation & usage guide
├── assets/
│   ├── logo.svg
│   └── usage-preview.png       # Rendered UI preview screenshot
├── rules/
│   └── AGENTS.md
└── skills/
    └── research-visual-explainer/
        ├── SKILL.md
        └── references/
            ├── research-checklist.md
            ├── html-ui-patterns.md
            ├── markdown-visual-patterns.md
            └── example-network-explainer.md
```

## Local Validation

```bash
agy plugin validate --strict .
```

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).

## License

**MIT + NO CLAUDE License (`MITNC-1.0`)** — SPDX identifier: `LicenseRef-MITNC-1.0`. See [LICENSE](./LICENSE) for the full text.

> Note: Based on [the-shop/mitnc](https://github.com/the-shop/mitnc), `MITNC-1.0` grants MIT-style permissions to everyone except Excluded Parties (Anthropic, PBC, its affiliates, personnel acting on its behalf, and its automated systems/models). Because it restricts a specific entity, it is **source-available** rather than an OSI-approved open-source license.
