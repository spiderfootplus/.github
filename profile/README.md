<div align="center">

<img src="mark.svg" width="96" alt="Spiderfootplus logo">

# Spiderfootplus

**Open-source OSINT and attack-surface automation that finishes its scans.**

One Rust binary — CLI, web UI, REST API and MCP server on the same engine.

[Website](https://spiderfootplus.com) · [Docs](https://spiderfootplus.com/docs) · [Modules](https://spiderfootplus.com/modules) · [Correlation rules](https://spiderfootplus.com/rules) · [Main repository](https://github.com/spiderfootplus/spiderfootplus)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://github.com/spiderfootplus/spiderfootplus/blob/main/LICENSE)
[![Built with Rust](https://img.shields.io/badge/built%20with-Rust-dea584?logo=rust)](https://github.com/spiderfootplus/spiderfootplus)
[![MCP server](https://img.shields.io/badge/MCP-server-0a0a0a)](https://spiderfootplus.com/docs)
[![Follow @osintversehq](https://img.shields.io/badge/follow-%40osintversehq-0a0a0a?logo=x)](https://x.com/osintversehq)

</div>

---

## What is Spiderfootplus?

Spiderfootplus is an open-source **OSINT and external attack-surface scanner** for
security teams, penetration testers and researchers. Give it a domain, IP,
netblock, ASN, email, username or crypto address: its modules query public
sources, probe what they find and feed each other until nothing is left to
discover. Correlation rules then turn the results into findings, and every scan
ends with a **graded report (A–F)**.

It is a modern, Rust-native successor to the classic
[SpiderFoot](https://github.com/smicallef/spiderfoot) workflow, and can still run
community SpiderFoot modules through an optional legacy bridge.

| | |
| --- | --- |
| 🔎 **Discovery** | DNS & brute force, certificate transparency, passive DNS, web archives, ASN → netblock → host expansion |
| 🛰️ **Probing** | HTTP fingerprinting, TLS posture, security headers, CORS, WAF/CDN detection, port scanning |
| 🧪 **Vulnerability checks** | 57 nuclei-compatible exposure templates, 43 secret detectors, CVE enrichment graded by CISA KEV and EPSS |
| 🧠 **Correlation** | 47 built-in rules that turn raw data into prioritised, evidence-backed findings |
| 🕶️ **OPSEC** | `--proxy` / `--tor` routing and `--strict` mode to drop modules that would leak your IP |
| 🤖 **AI-agent ready** | built-in MCP server for Claude, Cursor, VS Code and other agents |
| ⚙️ **CI/CD** | `--fail-on high`, SARIF output for GitHub code scanning, and a ready-made GitHub Action |

## Quick start

```sh
cargo install --locked --git https://github.com/spiderfootplus/spiderfootplus spiderfootplus-cli
spiderfootplus scan example.com
```

No API key needed for a first result. Prebuilt binaries, Docker and other
install options are in the [installation guide](https://spiderfootplus.com/docs).

## Repositories

| Repository | Description |
| --- | --- |
| [**spiderfootplus**](https://github.com/spiderfootplus/spiderfootplus) | The scanner: engine, 55 native modules, templates, correlation rules, web UI, REST API, MCP server, Python & TypeScript SDKs |

## Get involved

- ⭐ **Star** the [main repository](https://github.com/spiderfootplus/spiderfootplus) to follow releases
- 💬 Ask questions and share ideas in [Discussions](https://github.com/spiderfootplus/spiderfootplus/discussions)
- 🛠️ Contribute a module, template or rule — start with [CONTRIBUTING.md](https://github.com/spiderfootplus/spiderfootplus/blob/main/CONTRIBUTING.md)
- 🔐 Report vulnerabilities privately — see the [security policy](https://github.com/spiderfootplus/spiderfootplus/blob/main/SECURITY.md)

## Responsible use

Spiderfootplus actively contacts the systems it scans. Use it **only** on assets
you own or are explicitly authorised, in writing, to assess.

---

<div align="center">
<sub>
Built and maintained by <a href="https://osintverse.com">Osintverse</a> ·
<a href="https://x.com/osintversehq">X</a> ·
<a href="https://www.linkedin.com/company/osintverse">LinkedIn</a><br>
Spiderfootplus is an independent project and is not affiliated with or endorsed by the original SpiderFoot project or its owners.
</sub>
</div>
