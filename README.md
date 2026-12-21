# Research & Visual Explainer

A Google Antigravity plugin that enforces a **research-first, never-rush** workflow and explains complex concepts, architectures, and project relationships visually using interactive HTML/CSS/SVG UIs or graphical Markdown (Mermaid diagrams, tables, and callouts).

## Installation

### Option 1: Using the Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/ehs22n/research-visual-explainer
```

Verify the installation:

```bash
agy plugin list
```

### Option 2: Manual Global Install

Clone this repository directly into your global Antigravity plugins directory:

**Windows (PowerShell):**

```powershell
git clone https://github.com/ehs22n/research-visual-explainer.git "$env:USERPROFILE\.gemini\config\plugins\research-visual-explainer"
```

**macOS / Linux:**

```bash
git clone https://github.com/ehs22n/research-visual-explainer.git ~/.gemini/config/plugins/research-visual-explainer
```

### Option 3: Project-Scoped (Team Share)

Copy or submodule the plugin into a repository's `.agents/plugins/` directory so everyone working on that project gets it automatically:

```text
<project-root>/.agents/plugins/research-visual-explainer/
```

## How It Works

1. **Always-on rule (`rules/AGENTS.md`)** reminds the agent to never rush conceptual, architectural, comparison, or project questions and to research thoroughly before answering or drawing.
2. **Progressive skill (`skills/research-visual-explainer/SKILL.md`)** runs a 5-phase workflow:
   - **Phase 0 — Classify:** Conceptual, project/codebase, hybrid/audit, or trivial lookup (skip diagrams when a visual adds no value).
   - **Phase 1 — Deep Research:** Authoritative sources for general topics; real file reads, call-graph tracing, and tests for codebases.
   - **Phase 2 — Evidence Map & Format Selection:** Verify every node and arrow, then choose plain text, graphical Markdown/Mermaid, inline interactive HTML/CSS/SVG (`<= 450px`), or a standalone HTML artifact (`> 450px`).
   - **Phase 3 — Build Visual:** Follows Antigravity semantic theming, responsive layouts, accessibility, and multilingual/RTL BiDi support when replying in RTL languages.
   - **Phase 4 — Verify:** Audits factual grounding, HTML/CSS safety, Mermaid syntax, and concise accompanying chat prose.

## What's Inside

```text
research-visual-explainer/
├── plugin.json
├── README.md
├── LICENSE
├── assets/
│   └── logo.svg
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

## Usage Examples

- **Conceptual question:** "What is a network? How do devices connect to each other?"
- **Project question:** "Trace the authentication flow between the frontend and database in this repo and explain it visually."
- **Markdown preference:** "Research microservices architecture and explain it with a Mermaid diagram and comparison table in Markdown."
- **Trivial question:** "What command checks the Node.js version?" → Answers concisely with no unnecessary diagram.

## Local Validation

```bash
agy plugin validate --strict .
```

## License

MIT — see [LICENSE](./LICENSE).
