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

> **Disabled by default.** Antigravity's Additional Terms §6 was rewritten on 2026-12-01. It now permits *"running the unmodified Antigravity harness through its supported interfaces — such as wrapping it with a third-party UI (for example, via Agent Client Protocol), calling it as a tool or subagent from another harness, using the Antigravity CLI in headless mode"*. It still prohibits using Antigravity credentials directly inside third-party software, and repurposing the harness *"as a raw model proxy for an external agent loop or inference backend"*.
>
> This plugin is the second shape, and Google named it specifically in [antigravity-cli#1701](https://github.com/google-antigravity/antigravity-cli/issues/1701): *"using agy acp as a model provider underneath OpenCode … by injecting OpenCode's agent system prompt and turning off Antigravity's built-in tools so OpenCode runs the coding loop instead"*. The two places that do it are `src/session.ts:59` (`permissions.deny` for agy's own tools) and `src/prompt.ts:108` (the `<opencode-system>` block telling agy its built-in tools are refused).
>
> It does **not** touch credentials: no OAuth token is read and no Antigravity endpoint is called, so §6(a) is already satisfied. The compliant form is the one the same clause permits — call `agy` as a tool or subagent and let it keep its own loop, tools and system prompt. Until that rework lands it stays behind `OPENCODE_AGY_ENABLE=1`.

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
