---
name: trace-references
description: "Where one exported or top-level name of one file is imported and used in a public GitHub repository at a fixed commit, plus the files that depend on that file. Output is identifiers, line numbers and paths only; target code is never executed. Use when: the user asks where a symbol or file is referenced inside a public GitHub repository at a given commit"
---

# Trace References

Where one exported or top-level name of one file is imported and used in a public GitHub repository at a fixed commit, plus the files that depend on that file. Output is identifiers, line numbers and paths only; target code is never executed.

Use when: the user asks where a symbol or file is referenced inside a public GitHub repository at a given commit

Call the `trace-references` tool of the `reader-intelligence` MCP server. Do not guess arguments; ask the user for missing ones.
