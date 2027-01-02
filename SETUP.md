# Setup: run Claude Code on any Anthropic-compatible endpoint

**Agent instruction:** if someone says "follow `github.com/jovylle/claude-code-profiles/SETUP.md`", do exactly the steps below. Stop and ask the human only at step 2 (the API key). After every step run its **Checkpoint**. If a checkpoint fails, fix it before moving on and tell the human which line failed.

Result: one or more isolated Claude Code instances (called *profiles*). Each profile has its own endpoint, model, API key and config folder. Run them side by side.

## Rules

- Never put an API key in this repo, in chat, in shell history, or in a commit.
- Never touch the user's default `~/.claude`. Each profile uses its own `CLAUDE_CONFIG_DIR`.
- Do not run any downloaded script. Only run `bin/cc-profile` from this repo after reading it.
- Never probe the install with a bare `claude --version`. Without `CLAUDE_CONFIG_DIR` it can migrate the default `~/.claude` and `~/.claude.json` (seen on Windows). Use `command -v claude`, or `cc-profile run <name> --version`.

## 1. Install

```bash
# Claude Code (skip if `command -v claude` prints a path)
npm install -g @anthropic-ai/claude-code

git clone https://github.com/jovylle/claude-code-profiles ~/claude-code-profiles
mkdir -p ~/.local/bin && ln -sf ~/claude-code-profiles/bin/cc-profile ~/.local/bin/cc-profile
# make sure ~/.local/bin is on PATH
```

**Windows:** use Git Bash (WSL needs a distro and virtualization). In Git Bash `ln -sf` silently copies the file, so use a wrapper instead:

```bash
printf '#!/usr/bin/env bash\nexec "$HOME/claude-code-profiles/bin/cc-profile" "$@"\n' > ~/.local/bin/cc-profile
```

Also on Windows: `chmod 600` does nothing on NTFS (the user-profile folder permissions protect the file), the `KEY_CMD` Keychain example is macOS-only, and npm 11 may print an `install-scripts` warning for the Claude Code package, which is expected. The repo forces LF line endings through `.gitattributes`.

**Checkpoint 1:** `command -v claude` and `command -v cc-profile` each print a path, and `cc-profile list` runs without an error (an empty list is fine). If `cc-profile` is missing, `~/.local/bin` is not on PATH.

## 2. Create a profile (the human supplies the key)

Pick a short name (`ds`, `work`, `kimi`...). Use the provider's **Anthropic-compatible** base URL.

```bash
cc-profile new ds deepseek   # template: deepseek | vercel-ai-gateway | opencode-go
```

This creates `~/.config/cc-profiles/ds.env` (mode 600) from the chosen template in `profiles/` (default `deepseek`, so always name the template for other providers). The human edits it and fills in:

| Variable | Meaning |
|---|---|
| `ANTHROPIC_BASE_URL` | Provider's Anthropic-compatible URL |
| `ANTHROPIC_AUTH_TOKEN` | Their own API key |
| `ANTHROPIC_MODEL` | Main model id |
| `ANTHROPIC_SMALL_FAST_MODEL` | Cheap model for background tasks (can equal the main one) |

An agent must not read the key back or print it. If the human prefers the Keychain, set `KEY_CMD` in the env file (see the example).

**Checkpoint 2** (after the human has saved the key): `CC_DOCTOR_NO_NET=1 cc-profile doctor ds`. It checks the file, the URL style, the key shape (length only), the model ids and the isolation, without any network call. Expect `RESULT: 0 fail`. Each FAIL line ends with a `fix:` hint.

## 3. Run

```bash
cc-profile run ds            # starts claude with that profile
cc-profile run ds -p "say hi" # extra args go to claude
cc-profile list              # shows profiles, never keys
```

Multiple instances: open another terminal and run another profile. Two runs of the **same** profile share its folder, so use different profile names when you need separate history. Each profile keeps its own history, settings and login state in `~/.claude-profiles/<name>/`.

## 4. Verify (final gate)

```bash
cc-profile doctor ds --full
```

This runs every stage in order: file, URL, key, models, isolation, then a `GET /v1/models` call (key accepted, model id listed), a tiny `POST /v1/messages` call, and a real `claude -p` call from a neutral folder. Expect `RESULT: 0 fail`. The manual equivalent is `cc-profile run ds -p "reply with the single word: ok"`, which should print `ok`.

**Report back to the human:** the `RESULT:` line and every WARN/FAIL line. Never paste the key or the env file.

If a stage fails, use the `fix:` line, or this table:

| Symptom | Cause |
|---|---|
| 401 / auth error | Wrong or empty key; check `ANTHROPIC_AUTH_TOKEN` |
| 404 / model not found | `ANTHROPIC_MODEL` is not a valid id for that provider |
| Asks to log in to Anthropic | Env file not loaded; run via `cc-profile run`, not plain `claude` |
| Timeouts on long tasks | Raise `API_TIMEOUT_MS` |
| `401 Invalid credential`, and requests reach the wrong provider | A settings file in the current directory overrode the profile (from `$HOME` that is your default config folder). `cc-profile run` passes `--setting-sources user` to prevent this; if you call the CLI yourself, add that flag |
| `403 no_providers_available` / `RestrictedModelsError` (Vercel) | The key is scoped to Vercel Token Pass. Only models in that key's `/v1/models` list work; use a normal AI Gateway key for other models |
| `[claude-code:unrecognized_model] {...}` printed before the answer | Harmless: a background request (session title or sdk query) the gateway rejects, even when the model variables are set. Exit code and reply are fine |

## Providers

Copy a template from `profiles/` into your profile env file.

| Provider | Template | Base URL | Status |
|---|---|---|---|
| DeepSeek | `deepseek.env.example` | `https://api.deepseek.com/anthropic` | Untested here |
| Vercel AI Gateway | `vercel-ai-gateway.env.example` | `https://ai-gateway.vercel.sh/claude-code` | Tested 2026-12-30 (Windows) and 2027-01-02 (macOS, three machines): works with `claude-code/...` model ids, including `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]` |
| OpenCode Go | `opencode-go.env.example` | `https://opencode.ai/inference/go` | Base URL from docs; Messages path unverified |

**Which URL works:** the CLI speaks the Messages API and calls `<base>/v1/messages`. Give it the base URL only. An OpenAI-style URL such as `.../v1/responses` or `.../v1/chat/completions` will not work; find the provider's Messages-compatible base URL, or put a translating proxy in front.

Model ids change often; check the provider's current list.

**Vercel notes (tested 2026-12-30 and 2027-01-02 on Token Pass keys):** on the `/claude-code` endpoint, ids carry a `claude-code/` prefix, for example `claude-code/zai/glm-5.3-flash[1m]` and `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]`. List what your key can use with `GET <base>/v1/models` (send the key as a bearer token). Set both model variables to an id from that list. For the DeepSeek setup, set `ANTHROPIC_MODEL` and `ANTHROPIC_SMALL_FAST_MODEL` both to `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]`.

Different keys see different lists: on 2027-01-02 one Token Pass key listed 9 models and another listed 278, and a model can appear later (`claude-code/river/river-1-base[1m]` showed up between runs). Always check against your own key's live list, not a copy from another machine.

## Remove a profile

```bash
cc-profile rm ds   # deletes the env file and ~/.claude-profiles/ds
```
