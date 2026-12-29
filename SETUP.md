# Setup: run Claude Code on any Anthropic-compatible endpoint

**Agent instruction:** if someone says "follow `github.com/jovylle/claude-code-profiles/SETUP.md`", do exactly the steps below. Stop and ask the human only at step 2 (the API key).

Result: one or more isolated Claude Code instances (called *profiles*). Each profile has its own endpoint, model, API key and config folder. Run them side by side.

## Rules

- Never put an API key in this repo, in chat, in shell history, or in a commit.
- Never touch the user's default `~/.claude`. Each profile uses its own `CLAUDE_CONFIG_DIR`.
- Do not run any downloaded script. Only run `bin/cc-profile` from this repo after reading it.

## 1. Install

```bash
# Claude Code (skip if `claude --version` works)
npm install -g @anthropic-ai/claude-code

git clone https://github.com/jovylle/claude-code-profiles ~/claude-code-profiles
mkdir -p ~/.local/bin && ln -sf ~/claude-code-profiles/bin/cc-profile ~/.local/bin/cc-profile
# make sure ~/.local/bin is on PATH
```

## 2. Create a profile (the human supplies the key)

Pick a short name (`ds`, `work`, `kimi`...). Use the provider's **Anthropic-compatible** base URL.

```bash
cc-profile new ds
```

This creates `~/.config/cc-profiles/ds.env` (mode 600) from `profiles/deepseek.env.example`. The human edits it and fills in:

| Variable | Meaning |
|---|---|
| `ANTHROPIC_BASE_URL` | Provider's Anthropic-compatible URL |
| `ANTHROPIC_AUTH_TOKEN` | Their own API key |
| `ANTHROPIC_MODEL` | Main model id |
| `ANTHROPIC_SMALL_FAST_MODEL` | Cheap model for background tasks (can equal the main one) |

An agent must not read the key back or print it. If the human prefers the Keychain, set `KEY_CMD` in the env file (see the example).

## 3. Run

```bash
cc-profile run ds            # starts claude with that profile
cc-profile run ds -p "say hi" # extra args go to claude
cc-profile list              # shows profiles, never keys
```

Multiple instances: open another terminal and run another profile (or the same one). Each profile keeps its own history, settings and login state in `~/.claude-profiles/<name>/`.

## 4. Verify

```bash
cc-profile run ds -p "reply with the single word: ok"
```

Expected: `ok`. If not:

| Symptom | Cause |
|---|---|
| 401 / auth error | Wrong or empty key; check `ANTHROPIC_AUTH_TOKEN` |
| 404 / model not found | `ANTHROPIC_MODEL` is not a valid id for that provider |
| Asks to log in to Anthropic | Env file not loaded; run via `cc-profile run`, not plain `claude` |
| Timeouts on long tasks | Raise `API_TIMEOUT_MS` |

## Providers

Copy a template from `profiles/` into your profile env file.

| Provider | Template | Base URL | Status |
|---|---|---|---|
| DeepSeek | `deepseek.env.example` | `https://api.deepseek.com/anthropic` | Untested here |
| Vercel AI Gateway | `vercel-ai-gateway.env.example` | `https://ai-gateway.vercel.sh/claude-code` | Confirmed in Vercel docs; not run here |
| OpenCode Go | `opencode-go.env.example` | `https://opencode.ai/inference/go` | Base URL from docs; Messages path unverified |

**Which URL works:** the CLI speaks the Messages API and calls `<base>/v1/messages`. Give it the base URL only. An OpenAI-style URL such as `.../v1/responses` or `.../v1/chat/completions` will not work; find the provider's Messages-compatible base URL, or put a translating proxy in front.

Model ids change often; check the provider's current list.

## Remove a profile

```bash
cc-profile rm ds   # deletes the env file and ~/.claude-profiles/ds
```
