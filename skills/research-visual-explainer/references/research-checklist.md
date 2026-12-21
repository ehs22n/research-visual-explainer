# Deep Research Checklist (Anti-Rushing Gate)

Use this checklist in **Phase 1** before designing any explanation or graphic.
Check off every applicable item; do not skip straight to drawing.

## A. Conceptual / Technical Questions (e.g., "What is a network?", "How does TLS work?")

- [ ] **Definition & Purpose:** Found an authoritative definition (official docs,
      RFC, MDN, IEEE/IETF, university/vendor architecture guides — not a random
      SEO blurb).
- [ ] **Building Blocks / Taxonomy:** Identified the real core components and
      their exact roles (e.g., for networks: hosts/endpoints, NIC, switch, router,
      AP, modem, media/links, protocols).
- [ ] **Connections & Boundaries:** Verified *how* components actually connect
      and talk (physical vs. logical links, LAN vs. WAN vs. Internet, layer
      encapsulation, direction of control vs. data flow).
- [ ] **End-to-End Trace:** Traced at least one concrete example step by step
      (e.g., typing a URL → DNS lookup → ARP/switch L2 frame → router L3 hop →
      TCP/TLS handshake → HTTP response).
- [ ] **Comparisons / Variants:** Collected key distinctions people confuse
      (e.g., switch vs. router vs. hub; IP vs. MAC; LAN vs. MAN vs. WAN; TCP vs.
      UDP).
- [ ] **Cross-Check:** Confirmed contested or nuanced numbers/details with at
      least two independent reputable sources.
- [ ] **Citations Saved:** Kept exact URLs/source names to cite in the answer
      or artifact footer.

## B. Project / Codebase Questions (e.g., "How does this project work?")

- [ ] **Repo Overview:** Listed top-level files/directories and read project
      manifests (`package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`,
      `pubspec.yaml`, `docker-compose.yml`, etc.).
- [ ] **Entry Points Located:** Read actual bootstrap/entry files (e.g.,
      `main.*`, `index.*`, `app.*`, route tables, CLI entrypoint).
- [ ] **Data & Control Flow Traced:** Followed real function calls, imports,
      API endpoints, middleware, IPC/RPC boundaries, events, and DB queries from
      input to output.
- [ ] **Upstream & Downstream Checked:** Searched for both callers (who invokes
      this?) and callees (what does this depend on?).
- [ ] **State / Config / Errors Checked:** Inspected env vars, feature flags,
      schemas, migrations, caches, and error/retry paths.
- [ ] **Tests & Docs Cross-Checked:** Read relevant tests and READMEs to verify
      intended behavior vs. current implementation (note any drift!).
- [ ] **Large Repo Delegation:** If spanning many directories or dozens of
      files, launched a `research` subagent for broad discovery, then personally
      read the critical files cited in the diagram.
- [ ] **Line-Level Provenance:** Saved exact `file:///abs/path#Lstart-Lend`
      references for every major node and edge you plan to draw.
- [ ] **Zero Guesswork:** Verified you did NOT invent a file, module, service,
      queue, table, or arrow that you didn't actually see.

## C. Hybrid Questions (Project vs. Standard / Debugging / Trade-offs)

- [ ] Completed **both** Checklist A (external standard/spec) and Checklist B
      (actual project implementation).
- [ ] Built a side-by-side list: **What the repo currently does** vs. **What the
      standard recommends** vs. **Concrete gap/risk**.
- [ ] Flagged any version-specific behavior (check actual installed dependency
      versions in lockfile/manifest before searching docs).

## D. Anti-Rushing Self-Audit (Stop & Check Before Drawing)

Ask yourself these 4 questions before starting Phase 2:

1. *Did I read enough primary material to be surprised by at least one nuance,
   edge case, or actual detail I wouldn't have written from guesswork?*
2. *Can I put a specific, accurate label on every single arrow in my planned
   diagram (instead of generic "connects to" or "talks to")?*
3. *Am I hiding any uncertainty? (If something is inferred or unreadable, mark
   it clearly as unverified/inferred in the diagram and prose.)*
4. *Is a visual actually helpful here, or would 2 crisp sentences answer the
   question better?*
