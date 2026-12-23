# Atlassian Forge remote agent skill

[![skills.sh](https://skills.sh/b/francox9/atlassian-forge-remote-agent)](https://skills.sh/francox9/atlassian-forge-remote-agent)

An agent skill that takes a developer from an empty folder to a **remote A2A agent that Jira can assign work to, @mention and chat with**, through an Atlassian Forge [`rovo:agentConnector`](https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-agent-connector/) app, and proves each step works with scripted checks against a real Jira site.

Works with Claude Code, Codex, Cursor and the other agents that read [Agent Skills](https://agentskills.io).

## Install

```bash
npx skills add francox9/atlassian-forge-remote-agent
```

Claude Code plugin marketplace:

```
/plugin marketplace add francox9/atlassian-forge-remote-agent
/plugin install atlassian-forge-remote-agent@atlassian-forge-remote-agent
```

Then ask your agent something like *"build me a test A2A agent for our Jira site"*.

## What it does

| Phase | Result |
|---|---|
| Questions, environment | One batch of setup questions; a machine check (Node version Forge CLI 16 accepts, Forge CLI, credentials, Developer Space, free port, outbound access for the tunnel, the test site) with the exact fix for each problem |
| Scaffold | A Forge app (`rovo:agentConnector`, A2A 1.0, streaming) plus an agent server in **Python** or **TypeScript** with Forge Invocation Token verification built in |
| Local test | Unit tests and a contract test that plays Jira against the agent (assignment, polling, input request, contexts, cancel, error codes, streaming, 401 without a token) |
| Site test | Tunnel or hosted URL verified from outside, deploy (approval rules explained), install on your Rovo site, then scripted assignment, @mention and input request checked against the agent log, plus chat and cancel in the Jira UI |
| Build stage (optional) | Turns the stub into a working agent: **inactive until an admin configures it** (Forge agent configuration state), a UI Kit admin page, a real LLM tool loop (any OpenAI-compatible model) that reads Jira as the invoking user and **streams its steps**, and a "finished this task" comment written as the agent |

Every step leaves evidence in a resumable state file, so a failed run continues where it stopped, and a phase only advances once its checks passed.

## Prerequisites

- macOS or Linux, Python 3.10+, Node.js ≥ 24.22.1 (or ≥ 22.23.4); the skill installs the Forge CLI if you agree
- An Atlassian API token, saved in a file
- A **Jira Cloud site with Rovo on** where you are a site admin ("Ask Rovo" shows in Jira's top bar). No such site? `forge site provision` gives a free 90-day demo site with Rovo. Free Cloud developer sites and organizations whose admin uses a gmail.com/outlook.com address do not get Rovo, so agents never appear there
- A way for Jira to reach the agent over HTTPS: a Cloudflare or ngrok quick tunnel on an open network, or a hosted URL on a corporate one (the skill explains the trade-offs)

## How it was tested

The skill was developed against a live Forge demo site and then run end to end by fresh agents that had only the skill, several times; every workaround they needed became a fix. The scenarios are in [`evals/`](evals/).

## Layout

```
skills/atlassian-forge-remote-agent/
├── SKILL.md          entry point: scripts, workflow checklist, rules
├── references/       loaded per phase (questions, environment, reachability, forge-app, testing, build, ...)
├── scripts/          stdlib-only Python: state, environment check, Forge runner, agent control, tests, smoke checks
└── assets/templates/ Forge app, Python and TypeScript agents, build-stage overlay, TESTING.md
evals/                scenarios for maintainers
```

## Disclaimer

Community project, not affiliated with, endorsed by or supported by Atlassian. Atlassian, Jira, Forge and Rovo are trademarks of Atlassian. Agent configuration state is an Atlassian Early Access Program API and may change.

## License

[Apache-2.0](LICENSE)
