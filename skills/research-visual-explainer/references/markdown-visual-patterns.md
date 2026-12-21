# Graphical Markdown & Mermaid Patterns

Use these patterns whenever the user asks for `.md` / Markdown, when a concise
diagram inside the chat conveys the idea cleanly without needing custom HTML,
or when writing a structured multi-diagram research report artifact.

## 1. Safe Mermaid Syntax Rules

Only use supported Mermaid diagram types:
- `flowchart TD` / `flowchart LR` / `graph TD` / `graph LR`
- `sequenceDiagram`
- `stateDiagram-v2` / `stateDiagram`
- `classDiagram`
- `erDiagram`
- `xychart-beta`

Do **not** use unsupported types (like `timeline`, `gantt`, `mindmap`, or `C4Context`);
model timelines and roadmaps with `flowchart LR` or clean Markdown tables.

### Quoting & Rendering Guards
1. **Always quote labels** that contain parentheses `()`, brackets `[]`, braces
   `{}`, colons `:`, slashes `/`, or non-ASCII punctuation:
   ```mermaid
   flowchart LR
     PC["User Device (Host / NIC)"] -->|"Ethernet Frame (L2)"| SW["Switch (L2)"]
     SW -->|"IP Packet (L3)"| RT["Router (Gateway)"]
     RT -->|"NAT + Routing"| ISP["Internet Service Provider (ISP)"]
   ```
2. **Never put HTML tags** (`<br/>`, `<b>`, `<span>`) inside Mermaid node
   labels; keep labels short and crisp.
3. **Always use ASCII node IDs** (`client`, `auth_svc`, `db_users`) regardless
   of label language to prevent parser bugs and BiDi reordering.
4. **Label every edge** with exact protocol, event, method, or data passed.
5. **Group logically with `subgraph`** (keep 5–10 nodes per diagram; split
   larger architectures into separate Overview + Detail diagrams).

## 2. Picking the Right Diagram Type

| Question Shape | Best Mermaid Type |
| :--- | :--- |
| System architecture, network topology, module dependencies | `flowchart LR` or `flowchart TD` with `subgraph` |
| Request/response lifecycle, auth handshake, API call chain | `sequenceDiagram` with `participant` & `activate`/`deactivate` |
| Object/connection lifecycle (e.g., TCP states, job status) | `stateDiagram-v2` |
| Database tables / domain entity relations | `erDiagram` |
| Classes / interfaces / inheritance in a codebase | `classDiagram` |
| Verified numeric benchmarks or comparisons | `xychart-beta` |

## 3. High-Clarity Markdown Report Structure

When writing a graphical Markdown explanation (inline or standalone `.md`
artifact):

1. **Direct Summary (2–3 lines):** Core answer grounded in research.
2. **Main Visual Diagram:** Clean Mermaid diagram showing components & edges.
3. **Interactive/Structured Breakdown Table:**

   | Component / Layer | Primary Role | How It Connects | Standard / Reference File |
   | :--- | :--- | :--- | :--- |
   | `Switch` | Connects devices inside a local network (LAN) | Forwards frames by `MAC` address (Layer 2) | `IEEE 802.3` |

4. **End-to-End Trace (Step by Step):** Numbered flow from trigger to final
   response (or `sequenceDiagram`).
5. **Callout Alerts** (sparingly, never consecutive or nested):
   - `> [!NOTE]` for nuanced context or mental model tips
   - `> [!WARNING]` for common misconceptions or real pitfalls found in the repo
   - `> [!IMPORTANT]` for critical invariants or unknowns needing verification
6. **Verified Sources / Project Links:**
   - External concepts: authoritative docs/RFC URLs.
   - Codebase explanations: exact clickable links `[auth.ts](file:///abs/path/auth.ts#L42-L78)`.
