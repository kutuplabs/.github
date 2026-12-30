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
| [Resmi Gazete and SPK Monitor](https://apify.com/kutuplabs/resmi-gazete-spk-monitor) | Daily Official Gazette entries and Capital Markets Board bulletins |

## Free data client (open source, MIT)

| Tool | What it does |
| --- | --- |
| [tcmb-evds-client](https://github.com/kutuplabs/tcmb-evds-client) | Free Node client and CLI for Central Bank of Türkiye data, with your own free key |

## Paid add-ons (one-time purchase)

| Pack | What you get | Price |
| --- | --- | --- |
| [Agent Quota Ops Pack](https://buy.polar.sh/polar_cl_iQQhDgLQRxI7i8aa26BuN8honwiNaevstzqYg0xJ6KG) | Ready-made schedules, alerts and a weekly report for the free agent-quota-governor | $19 |
| [Windows Unattended Kit](https://buy.polar.sh/polar_cl_im3MoG1KqeJrASbHcwp3CtucsLPaklqOmQkt04Aumav) | Scheduled tasks without console windows, reboot-safe setup and a port watchdog | $15 |

## Industrial automation

| Tool | What it does |
| --- | --- |
| [twincat-library-reader](https://github.com/kutuplabs/twincat-library-reader) | Reads namespaces and function block types from a compiled TwinCAT/CODESYS .library file |

Questions and requests: open an issue on the relevant repository.
