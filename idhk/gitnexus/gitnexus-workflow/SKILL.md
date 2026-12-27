---
name: gitnexus-workflow
description: "Use the IDHK GitNexus workflow for a change in zed-syf, from impact analysis through the pre-commit check."
---

# IDHK change workflow

Use this workflow when requested. Start with the GitNexus MCP server's
`list_repos` result to confirm the local name of the zed-syf index.
Read `gitnexus://repo/{name}/context` for current counts and freshness.
If the index is missing or stale, consult `gitnexus-cli` before proceeding.

1. Explore unfamiliar code with `gitnexus_query({query: "concept"})` and
   `gitnexus_context({name: "symbolName"})`. Check the relevant clusters and
   processes using the resources listed in `gitnexus-guide`.
2. Before editing a function, class or method, run
   `gitnexus_impact({target: "symbolName", direction: "upstream"})`.
   Report direct callers, affected processes and risk. Warn the user before
   proceeding on HIGH or CRITICAL risk.
3. For symbol renames, use `gitnexus_rename` and review the proposed edits.
4. Before committing, run `gitnexus_detect_changes()` and verify the affected
   symbols and execution flows against the intended change. Report any
   unavailable checks explicitly.

Use `gitnexus-exploring`, `gitnexus-impact-analysis`, `gitnexus-debugging` or
`gitnexus-refactoring` for the detailed steps.
