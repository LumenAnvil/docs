# Security Policy

## Scope

This repository contains **documentation only** — Markdown files and static assets. There is no executable code, no server, and no dependency that processes untrusted input. As a result, traditional software vulnerabilities (injection, authentication bypass, RCE, etc.) do not apply here.

If you have found a security issue in one of the LumenAnvil **tools** rather than the docs:

| Tool | Repository |
| ---- | ---------- |
| Lumenscan CLI | [LumenAnvil/lumenscan](https://github.com/LumenAnvil/lumenscan) |
| Lumenscan Web | [LumenAnvil/lumenscan-web](https://github.com/LumenAnvil/lumenscan-web) |
| Lumenprint | [LumenAnvil/lumenprint](https://github.com/LumenAnvil/lumenprint) |
| Lumengate | [LumenAnvil/lumengate](https://github.com/LumenAnvil/lumengate) |

Each of those repositories has its own `SECURITY.md` with reporting instructions.

## Reporting a documentation security issue

If the docs themselves contain something that could mislead users into an insecure practice — for example, a code snippet that demonstrates a known-unsafe pattern without warning — please open an issue in this repository describing:

- The file and section
- Why the guidance is insecure
- What safer guidance should say

For anything sensitive (e.g., a documentation page that leaks credentials someone included in a screenshot), email the maintainers directly rather than opening a public issue.
