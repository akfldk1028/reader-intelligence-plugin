# Reader Intelligence — Privacy Policy

Effective date: 2026-12-13 (revised 2026-12-13)

Reader Intelligence is a read-only tool. It analyses public GitHub repositories at a fixed commit (directory structure, declared symbols, references). It never executes the analysed code and never accesses private repositories.

## What the service receives
- The tool arguments you or your AI assistant send: a public repository owner, name, full commit SHA and, for some tools, a symbol or file name.
- Standard request metadata from the hosting platform, including your IP address.
- No account, name, email address or payment information is requested or stored.

## What is stored and for how long
- **Usage limits:** to enforce per-caller limits, the service stores call counts and execution time per hour together with an identifier derived from your IP address (the first 12 hexadecimal characters of an unsalted SHA-256 hash of the address; for IPv6, of its /64 prefix). This identifier is pseudonymous, not anonymous: someone holding the records could link it back to an IP address. These records are deleted after about 48 hours.
- **Invocation records:** to make retries safe, the service keeps a record of each call: a hash of the request (not the request text itself), a request key scoped to the pseudonymous identifier, the tool name, timestamps and the tool result. The result describes the public repository that was analysed. These records have no automatic deletion: they are kept for as long as the service runs, to operate it and to answer retries. They are not sold or shared. You can ask for records to be deleted (see below).
- **Hosting logs:** the hosting provider (Render) keeps its own platform request logs under its privacy policy. The service itself logs errors only; an error message may name the repository, commit or symbol that was requested.

## Third parties
- The service downloads the requested public repository archive from GitHub's source archive download service. Your IP address is not forwarded to GitHub.
- Hosting: Render (application), Neon (database). They process data only to run the service.
- No advertising, analytics or tracking is used. Data is not sold.

## Your choices
- Do not send personal or confidential information in tool arguments; only public repository identifiers are needed.
- Questions or deletion requests: open an issue in the repository that hosts this policy.

## Changes
Changes to this policy are published in this file with a new effective date.
