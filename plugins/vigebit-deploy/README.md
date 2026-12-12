# Vigebit Deploy for OpenAI Codex & ChatGPT

Deploy full-stack **Next.js**, **Vite / React / Vue / Svelte / Astro**, and static web apps directly from **Codex** and **ChatGPT** to **[Vigebit](https://vigebit.com)** with **Artifact-First local builds** (zero server build CPU), built-in **PostgreSQL & VibeDB**, **VibeAuth** end-user login, **VibeFiles** uploads, **AES-256-GCM `.vault` secrets**, Vercel migration, runtime logs, and 1-second rollbacks.

## Installation

### From the Vigebit Codex Marketplace

```bash
# Add the Vigebit Codex marketplace
codex plugin marketplace add mvtctn/vigebit-codex-plugin
```

Then open **Plugins** in Codex / ChatGPT desktop, select the **Vigebit** marketplace, and install **Vigebit Deploy**.

### Optional: Connect Vigebit CLI & MCP Tools in Codex

1. Sign in via your browser once per machine (no manual token pasting into chat):

   ```bash
   npx vigebit login --web
   ```

2. Optionally add Vigebit's 20+ native MCP tools (`vibegit_*`) in `~/.codex/config.toml`:

   ```toml
   [mcp_servers.vigebit]
   command = "npx"
   args = ["-y", "vigebit", "mcp"]
   ```

Optional: set `VGIT_LANG=vi` (or run `npx vigebit config lang vi`) to switch CLI and MCP responses from English (default) to Vietnamese.

## Included Skills

| Skill | Purpose |
| :--- | :--- |
| `vigebit-deploy` | End-to-end Artifact-First workflow: verify login, detect framework, scaffold from templates, run pre-deploy health checks, deploy live, verify HTTP 200, inspect logs, and roll back safely. |
| `vigebit-database` | Provision and manage PostgreSQL & `window.VibeDB` tables, seed rows, set `VIBEDB_POLICY` (`read-only`, `public`, `rls`), write idempotent `.sql` migrations, and integrate `VibeAuth` & `VibeDB.files`. |
| `vigebit-vault` | Manage AES-256-GCM encrypted `.vault` environment variables, remediate hardcoded API keys, and call external APIs safely from static apps via `window.VibeDB.proxy`. |
| `vigebit-migrate-vercel` | Audit and migrate Vercel / Next.js projects (and optionally Supabase databases) to Vigebit with automatic backups and migration reports. |

## Security & Safety

- **Zero-Leak Secrets:** API keys and secrets are never embedded in client bundles or returned in plaintext. Static apps proxy secret-bearing API calls through `window.VibeDB.proxy` with `{{YOUR_API_KEY}}` substitution on the server.
- **Destructive Guardrails:** Rollbacks, destructive SQL (`DROP`, `TRUNCATE`, `DELETE`/`UPDATE` without `WHERE`), and row deletions always require explicit user confirmation.
- **No Credential Handling by the Agent:** Authentication happens directly in your browser via `npx vigebit login --web`.

## Links

- Website: https://vigebit.com
- Documentation: https://vigebit.com/guide/mcp
- Support: https://vigebit.com/support
- Privacy Policy: https://vigebit.com/privacy
- Terms of Service: https://vigebit.com/legal
