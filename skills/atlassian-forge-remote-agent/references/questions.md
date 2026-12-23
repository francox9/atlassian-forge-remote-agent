# Phase 1: questions

Ask all of these in one batch, with defaults filled in. Save each answer with
`state.py --project PROJECT_DIR set <key>=<value>` using the key exactly as in the first column: `answers.agent_name="…"`, `credentials.email="…"` (JSON values: `true`, `8080`, `"text"`).

| Key | Question | Default | Rule |
|---|---|---|---|
| `answers.agent_name` | What should the agent be called in Jira? | none, required | 1 to 30 characters (Forge rejects longer names). Shown in the assignee picker and Rovo chat. Must be unique on the site among agents. |
| `answers.agent_description` | One or two sentences: what does it do? | none, required | Shown to admins and users. Say what data leaves Jira if any (for example "work item text is sent to Acme"). |
| `answers.language` | Agent server language? | `python` | `python` (3.10+, Starlette) or `typescript` (Node, no framework). |
| `answers.streaming` | Stream progress to Jira as the agent works? | `true` | Strongly recommended by Atlassian. Polling (`GetTask`) works either way. |
| `answers.auth_mode` | Verify Atlassian's signed token on every request now, or start without auth? | `fit` | `none` only works for the local test; the skill switches to `fit` before anything is deployed. |
| `answers.demo_site` | Your Forge demo site, `<name>.atlassian.net`? | none | A site from `forge site provision` (Rovo on, you are admin). No demo site yet: answer "none"; phase 2 provisions one once the Forge CLI is logged in. Not a free Cloud developer site, not a site whose org admin is on gmail.com/outlook.com (no Rovo there). |
| `answers.dev_tunnel` | How will Jira reach the agent while you test? | `cloudflared` | `cloudflared` (free quick tunnel, needs outbound TCP/UDP 7844), `ngrok` (needs an account, outbound 443), or `hosted` (you deploy the agent to an HTTPS URL you control). On a corporate network or laptop, read [reachability](reachability.md) first; `hosted` is the only option that survives most corporate firewalls and is required for phase 6. |
| `answers.agent_port` | Local port for the agent | `8080` | Phase 2 checks it is free and suggests another if not. |
| `credentials.email` | Atlassian account email (the demo site's owner) | none | used by the Forge CLI and the smoke scripts |
| `credentials.token_file` | Path to a file holding your Atlassian API token | none | create the token at https://id.atlassian.com/manage-profile/security/api-tokens and save it in a file only you can read; the token itself never goes into chat or state |

Ask later, in phase 6 only: `share_site` (the company or partner site) and `prod_base_url` (the stable HTTPS URL of the hosted agent).

## Why a demo site

A demo site comes with Rovo on, so the agent shows up in the assignee picker and Rovo Chat without any admin work, and it holds only sample data, so nothing real leaves your company while you experiment. Install the **`production`** Forge environment on it (`forge install -e production --demo-site`): it behaves like a real install, and non-production environments can fail for users who are not app contributors. When the POC works, phase 6 moves it to the company's own site.

## Not asked, on purpose

- **Product**: Jira only. The manifest schema also accepts `confluence`, but the remote-agent guide and module reference document Jira only (checked 2026-12-02); see [platform-facts](platform-facts.md).
- **A2A version**: `1.0`. Remote agents in Jira support A2A 1.0 only.
- **LLM provider**: the stub has no model call. The developer plugs in their own agent in `agent.py` / `agent.ts` after the POC passes.
