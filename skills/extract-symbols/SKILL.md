---
name: extract-symbols
description: "Declarations (function, class, variable, class members) and exports of the JS/MJS/CJS files of a public GitHub repository at a fixed commit. Output is identifiers and paths only; target code is never executed. Use when: the user asks which functions, classes or exports a public GitHub repository declares at a given commit"
---

# Extract Symbols

Declarations (function, class, variable, class members) and exports of the JS/MJS/CJS files of a public GitHub repository at a fixed commit. Output is identifiers and paths only; target code is never executed.

Use when: the user asks which functions, classes or exports a public GitHub repository declares at a given commit

Call the `extract-symbols` tool of the `reader-intelligence` MCP server. Do not guess arguments; ask the user for missing ones.
