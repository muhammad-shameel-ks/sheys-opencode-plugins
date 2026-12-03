# sheys-opencode-plugins

Minimal, zero-bloat plugins for OpenCode V2 (`opencode v2.x`).

## Plugins

### `@shey/opencode-limits` ([`plugins/limits`](plugins/limits))

> **Compliant.** Quota comes from running `agy -p /usage` in headless mode, which the FAQ names as a permitted use. The plugin reads no credential and calls no Antigravity endpoint itself — `agy` owns its own sign-in — so nothing here needs to change under the 2026-12-01 terms.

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
> The binding text goes further than that summary. §6 as published today prohibits (a) using entitlements or credentials (such as OAuth tokens) provided by the Antigravity service directly within third-party software outside the official Antigravity runtime, (b) modifying or bypassing the runtime, or repurposing the harness "to act as a raw model proxy for an external agent loop or inference backend", and (c) sharing, pooling or reselling individual entitlements. It then says that running the unmodified harness through supported interfaces — a third-party UI via agent client protocol, calling it as a tool or subagent from another harness, headless `agy -p`, or supported configuration such as MCP servers and plugins — "is permitted", and that a breach suspends Antigravity access with an appeal path while leaving the broader Google account alone.
>
> Against those four rules this plugin measures up:
>
> | Rule | This plugin |
> |---|---|
> | Do not modify the harness or binary | Launches unmodified `agy` with supported CLI flags only |
> | Only ACP or headless `-p` | Headless stream-json sessions (`--input-format stream-json`) |
> | No internal APIs | No Antigravity quota endpoint, no userinfo call, no token read |
> | No account pooling | One local sign-in, nothing shared |
>
> The plugin launches the unmodified `agy` binary in headless stream-json mode (`--input-format stream-json --output-format stream-json`), denies agy's built-in tools through the supported `--settings` JSON (`src/session.ts:59`), and wraps the system prompt into the opening message (`src/prompt.ts:102`) — CLI flags and prompt text, not a harness change, and no credential is read or replayed. The part that stays open is the model-provider shape: OpenCode's agent loop drives and `agy` supplies model turns, which is close to what §6(b) calls a raw model proxy. An earlier staff answer in [antigravity-cli#1701](https://github.com/google-antigravity/antigravity-cli/issues/1701) called that shape over the line before the rewrite, so it stays behind `OPENCODE_AGY_ENABLE=1` until Google's review settles the reading.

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
