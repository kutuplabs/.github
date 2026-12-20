# Kutup Labs

Small, reliable tools for two jobs: running AI coding agents unattended, and getting Turkish finance and regulation data as clean JSON.

## Agent operations (open source, MIT)

| Tool | What it does |
| --- | --- |
| [agent-quota-governor](https://github.com/kutuplabs/agent-quota-governor) | A brake for scheduled agents: reads the real Claude Code and Codex quota, then defers the run, downgrades the model, or routes to the provider with the most headroom |
| [claude-read-guard](https://github.com/kutuplabs/claude-read-guard) | Claude Code hook that blocks whole-file reads of huge files and caps read bytes per session |
| [node-agent-utils](https://github.com/kutuplabs/node-agent-utils) | Atomic writes, hidden child processes, log rotation and a hang-detecting vitest runner for unattended runs on Windows |
| [claude-keep-awake-skill](https://github.com/kutuplabs/claude-keep-awake-skill) | Claude Code skill that keeps a remote-controlled session from idling out |

## Data APIs (on Apify, pay per result)

| API | What you get |
| --- | --- |
| [TEFAS Fund Data](https://apify.com/kutuplabs/tefas-fund-data) | Prices, returns and portfolio breakdown of Turkish investment funds |
| [KAP Fund Filings](https://apify.com/kutuplabs/kap-fund-filings) | Fund disclosures from Turkey's Public Disclosure Platform, with full text |
| [Resmi Gazete and SPK Monitor](https://apify.com/kutuplabs/resmi-gazete-spk-monitor) | Daily Official Gazette entries and Capital Markets Board bulletins |

## Industrial automation

| Tool | What it does |
| --- | --- |
| [twincat-library-reader](https://github.com/kutuplabs/twincat-library-reader) | Reads namespaces and function block types from a compiled TwinCAT/CODESYS .library file |

Questions and requests: open an issue on the relevant repository.
