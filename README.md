# sheys-opencode-plugins

Minimal, zero-bloat plugins for OpenCode V2 (`opencode v2.x`).

## Plugins

### `@shey/opencode-limits` ([`plugins/limits`](plugins/limits))

> **Compliant.** Quota comes from running `agy -p /usage` in headless mode, which §6 permits by name. No credential is read and no Antigravity endpoint is called, so nothing here needs to change under the 2026-12-01 terms.

A single-command (`/limits`) usage & quota viewer for OpenCode TUI with zero background polling, no sidebars/footers, no post-turn toasts, and zero LLM calls.

**Features:**
- Registers `/limits` in the `/` menu, command palette, and composer (`r` to refresh, `c` to copy, `Esc`/`q` to close).
- Works on both the OpenCode Home screen and inside active sessions.
- Auto-detects and queries only providers you have credentials for:
  - **Tier 1 (Subscriptions & Rolling Quotas):** OpenCode Go, OpenCode Zen, Claude (`anthropic` / Claude Code Keychain), OpenAI / Codex (`openai` / `codex` / `chatgpt`), GitHub Copilot, Google AGY, Antigravity (agy) CLI quota via `agy -p /usage` (only when `OPENCODE_AGY_ENABLE=1`; set `OPENCODE_AGY_PATH` to override the binary), Gemini CLI.
  - **Tier 2 (API-Key Quotas & Balances):** Kimi Code, Z.ai / Zhipu GLM, MiniMax, Ollama Cloud, OpenRouter, DeepSeek.
- 60s in-memory cache + `429` exponential backoff cooldown.

**Optional filter in `~/.config/opencode/opencode.json`:**
```json
{
  "plugins": [
    [
      "/Users/testuser/workspace/sandbox/sheys-opencode-plugins/plugins/limits",
      {
        "exclude": ["opencode-zen"]
      }
    ]
  ]
}
```

### `@shey/opencode-antigravity-agent` ([`plugins/antigravity-agent`](plugins/antigravity-agent))

> **Disabled by default, pending review.** Antigravity's Additional Terms §6 was rewritten on 2026-12-01, and Rody Davis (Staff DevRel for Antigravity, Google DeepMind) summarised the operational rules the same day: *"Some important things to callout are required for using Antigravity in other tools: Should not modify the harness or binary · Only use ACP or headless CLI -p method · Cannot use internal APIs · Cannot use account pooling."* He added: *"I am happy to work with and review any tools that use the supported methods to make sure they are compliant and we can adjust things on our side if there are still false flags."*
>
> The binding text is stricter than that summary, and it was tightened again after it. §6 of the Additional Terms, as published 2026-12-03: *"You must not abuse, harm, interfere with, or disrupt the Service. This includes, but is not limited to, using the Service in connection with products not provided by us. **Using third party software, tools, or services to access the Service (e.g. using OpenClaw with Antigravity OAuth) is a breach of this Agreement.** Such actions may be grounds for suspension or termination of your Antigravity and/or Gemini CLI accounts."* Read plainly, the prohibition it names is third-party access to the Service at all — token proxying being the example. Nothing here reads, stores or replays an `agy` credential, and the model is reached only through ACP or `agy -p`, which is the narrowest available interpretation. It is still an interpretation, which is why the default stays off.
>
> Against those four rules this plugin measures up:
>
> | Rule | This plugin |
> |---|---|
> | Do not modify the harness or binary | Launches unmodified `agy`, configures it over ACP only |
> | Only ACP or headless `-p` | ACP sessions; quota via `agy -p /usage` |
> | No internal APIs | No Antigravity quota endpoint, no userinfo call, no token read |
> | No account pooling | One local sign-in, nothing shared |
>
> What it does configure over ACP — denying agy's built-in tools (`src/session.ts:59`) and supplying a system prompt (`src/prompt.ts:108`) — is a supported ACP session setting, not a change to the harness. An earlier staff answer in [antigravity-cli#1701](https://github.com/google-antigravity/antigravity-cli/issues/1701) treated that shape as over the line, which is why this stays behind `OPENCODE_AGY_ENABLE=1` until the review above says otherwise.

Antigravity Agent: the Google Antigravity CLI (`agy`) as an OpenCode model provider, built the way OpenCode's native Claude Agent provider is. `agy` only supplies the model; OpenCode keeps its own tools, permissions, history, compaction, and subagents.

- Models come from `agy models` and appear as `antigravity-agent/<slug>` (Gemini, plus the Claude/GPT models your plan exposes).
- Sign in with `agy` once, then `/connect` → **Google** → **Antigravity Agent (agy CLI)**. The method only checks that `agy` is logged in; OpenCode never reads agy's credentials.
- agy's built-in file, shell, and URL tools are denied. OpenCode's tools reach agy as an MCP server; each call is held, run by OpenCode (permission prompts included), and the result is handed back to the same agy process.
- Quota shows up in `/limits` (5h and weekly, via `agy -p /usage`) only when `OPENCODE_AGY_ENABLE=1` is set.
- `OPENCODE_AGY_PATH` selects another `agy` binary. Requires Antigravity CLI to be installed and signed in on the same machine.
- Known gap: agy's `search_web` can't be blocked by a permission rule, so it stays available to the model.

```json
{
  "plugins": ["/Users/testuser/workspace/sandbox/sheys-opencode-plugins/plugins/antigravity-agent"]
}
```

## Development

```bash
npm run typecheck
npm run build
npm test
```
