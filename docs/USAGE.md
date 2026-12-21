# Usage & Installation Guide

This guide covers installing, using, updating, and validating **Research & Visual Explainer** in Google Antigravity.

![Example output showing a researched answer paired with an interactive network topology UI](../assets/usage-preview.png)

---

## 1. Prerequisites

- **Google Antigravity** (App, IDE, or CLI)
- Optional: **`agy` CLI** for one-command installation and validation
  - Windows (PowerShell):
    ```powershell
    irm https://antigravity.google/cli/install.ps1 | iex
    ```
  - Windows (`winget`):
    ```powershell
    winget install -e --id Google.AntigravityCLI
    ```
  - macOS / Linux:
    ```bash
    curl -fsSL https://antigravity.google/cli/install.sh | bash
    ```

---

## 2. Installation

### Option A: Install with `agy` CLI (Recommended)

```bash
agy plugin install https://github.com/ehs22n/research-visual-explainer
```

Verify it is installed and active:

```bash
agy plugin list
```

### Option B: Manual Global Install

Clone the repository into your global Antigravity plugins folder so it applies to every project and conversation:

- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/ehs22n/research-visual-explainer.git "$env:USERPROFILE\.gemini\config\plugins\research-visual-explainer"
  ```
- **macOS / Linux:**
  ```bash
  git clone https://github.com/ehs22n/research-visual-explainer.git ~/.gemini/config/plugins/research-visual-explainer
  ```

### Option C: Workspace / Team Install

To share the plugin with everyone working on a single repository, place it inside:

```text
<project-root>/.agents/plugins/research-visual-explainer/
```

Commit that folder (or add it as a Git submodule) so Antigravity discovers it automatically when contributors open the repository.

---

## 3. How to Use It

Because the plugin ships with an always-on rule (`rules/AGENTS.md`), **no slash command or manual activation is required**. Simply ask your question normally.

### How Each Question Type Is Handled

| Question Type | Example Prompt | What the Plugin Enforces | Typical Output |
| :--- | :--- | :--- | :--- |
| **Conceptual / General** | *"What is a network? Show with a UI how devices connect."* | Searches authoritative docs/specs across multiple angles first (definition, components, connections, flow, misconceptions). | Inline interactive HTML/CSS/SVG UI (`<= 450px`) or standalone `.html` artifact + short summary & sources. |
| **Project / Codebase** | *"Trace how authentication connects frontend, API, and database in this repo."* | Reads manifests, entry points, routes, callers/callees, schemas, and tests before drawing anything. | Grounded architecture diagram with real `file:///path#L...` links — zero invented nodes or edges. |
| **Hybrid / Audit** | *"Is our caching strategy aligned with best practices?"* | Traces both the actual repository code and external standards/docs for installed versions. | Side-by-side comparison (`Actual` vs. `Recommended`) highlighting real gaps and risks. |
| **Trivial / Atomic** | *"What command prints the Node.js version?"* | Confirms the answer quickly without forcing visual clutter. | Concise plain-text reply (no unnecessary diagram). |

### Controlling the Visual Format (Optional)

The agent automatically chooses the cleanest format, or you can request one explicitly:

- **Interactive inline UI:** *"Explain this with an HTML/CSS UI."*
- **Full multi-tab explorer:** *"Build a standalone interactive HTML dashboard for this architecture."*
- **Graphical Markdown:** *"Explain with Markdown and a Mermaid diagram."*
- **Extra depth:** *"Research this thoroughly first and verify every edge against the code."*

### Multilingual & RTL Support

The plugin instructions and source files are written in English, and the agent responds in **your prompt's language**. For right-to-left (RTL) languages, it automatically configures `dir="rtl"` for prose and UI labels while wrapping code, protocols, IPs, ports, and file paths in `dir="ltr"` / `font-mono` so bidirectional text renders cleanly.

---

## 4. Managing, Updating & Validating

- **Open in Antigravity UI:** Use `customization://research-visual-explainer` in chat (or open **Customizations / Plugins**) to inspect components and toggle the plugin on or off live.
  - *Tip:* If a freshly installed plugin does not appear immediately in the desktop UI cache, refresh the UI or restart Antigravity once.
- **Update (manual clone):**
  ```bash
  git -C ~/.gemini/config/plugins/research-visual-explainer pull
  ```
- **Validate locally after edits:**
  ```bash
  agy plugin validate --strict .
  ```
- **Uninstall:** Remove the `research-visual-explainer` directory or disable/uninstall it from its plugin page in Antigravity Customizations.

---

## 5. How the Workflow Works Under the Hood

```text
Question
  └─ Phase 0: Classify (Conceptual | Project | Hybrid | Trivial)
       └─ Phase 1: Deep Research (Web specs / Real codebase trace — no rushing)
            └─ Phase 2: Evidence Map (Verified nodes, labeled edges, gaps)
                 └─ Format Decision (Plain text | Markdown + Mermaid | Inline HTML | Standalone HTML)
                      └─ Phase 3: Build Visual (Semantic theme tokens, responsive, accessible)
                           └─ Phase 4: Audit (Facts, theme safety, BiDi, Mermaid syntax, concise prose)
```

For full authoring details, inspect:
- `rules/AGENTS.md` — Always-on protocol
- `skills/research-visual-explainer/SKILL.md` — 5-phase procedure
- `skills/research-visual-explainer/references/` — Checklists, HTML/CSS/SVG patterns, Mermaid syntax guards, and the worked network example
