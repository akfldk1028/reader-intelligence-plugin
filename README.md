# Reader Intelligence

Read-only analysis of public GitHub repositories at a fixed commit: directory structure, symbols and references. Target code is never executed.

This plugin connects Claude to the Reader Intelligence remote MCP server at https://reader-intelligence.onrender.com/mcp and adds one skill per tool that tells Claude when to call it.
Every request goes only to that server over HTTPS. The plugin runs no local code, installs no packages and reads nothing from your machine.

## Tools

- `extract-symbols`: Declarations (function, class, variable, class members) and exports of the JS/MJS/CJS files of a public GitHub repository at a fixed commit. Output is identifiers and paths only; target code is never executed.
- `repository-structure`: Directory tree, languages and JS relative import graph of a public GitHub repository at a fixed commit. Target code is never executed.
- `trace-references`: Where one exported or top-level name of one file is imported and used in a public GitHub repository at a fixed commit, plus the files that depend on that file. Output is identifiers, line numbers and paths only; target code is never executed.

## Setup

No account or API key is needed.

## Data handling

The arguments you pass to a tool are sent to the server to produce the result. See the privacy policy below for retention.

Privacy policy: https://github.com/akfldk1028/reader-intelligence-plugin/blob/main/PRIVACY.md

Support: https://github.com/akfldk1028/reader-intelligence-plugin/issues
