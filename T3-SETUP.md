# T3 Code setup: add a profile as a T3 provider

**Agent instruction:** if someone says "follow `github.com/jovylle/claude-code-profiles/T3-SETUP.md`", do the steps below. First finish [SETUP.md](SETUP.md) steps 1-4 (CLI installed, one profile passing `cc-profile doctor <name> --full`). Ask the human only for the API key and the base URL. After every step run its **Checkpoint**; if one fails, fix it before moving on and tell the human which line failed. The key never goes into chat, into this repo, or into a command line.

Result: a new provider in T3 Code (for example "Vercel AI Gateway") that runs the Claude Code harness against your endpoint. Its model picker shows only your custom model, and Opus, Sonnet and Haiku requests all map to that one model.

Tested on T3 Code Desktop 0.1.13 / server 0.1.17 on Windows, 2026-12-30. Route B (agent writes the files) was run end to end and worked; Route A (UI clicks) follows the labels of the installed app and was not clicked through live. Re-verified on T3 server 0.1.18 on macOS (headless `t3 serve`, three machines, 2027-01-02): the same secret file scheme, Route B, `t3-check --live`, and a real reply from a new thread all passed.

## How it works (read this once)

T3 stores providers as *instances* under `providerInstances` in `settings.json`. A `claudeAgent` instance has its own binary path, config folder (`homePath`), custom models and environment variables.

**Sensitive values are not in `settings.json`.** A variable marked sensitive is stored as `{"value":"","sensitive":true,"valueRedacted":true}`, and the real value sits in a separate secret file. If you hand-write the instance and skip the secret files, the base URL and key are empty. The CLI then falls back to its default endpoint and T3 shows the misleading error *"Claude could not authenticate. Sign in to Claude Code ... or run `claude auth login`"*. Never run `claude auth login` for a custom endpoint.

Where `settings.json` is (`userdata` below means its folder):
- T3 Desktop on Windows: `%USERPROFILE%\.t3-desktop\userdata\`
- Standalone `t3` server / macOS: `~/.t3/userdata/`

Both can exist with different content. Edit the one for the app you use. The running server watches `settings.json` and reloads on change; no restart needed.

Two routes. Route A needs the human at the screen. Route B lets an agent do everything except hold the key in chat.

## 1. Pick the values

| Field in T3 | Value |
|---|---|
| Label | e.g. `Vercel AI Gateway` (the tested Mac setup uses `vercel`) |
| Instance ID | e.g. `claudeAgent_vercel` (letters, digits, `-`, `_`; start with a letter). The tested Vercel + DeepSeek instance is `claudeAgent_vercel_deepseek` |
| Binary path | macOS/Linux: output of `command -v claude` (on SSH sessions `~/.local/bin` may not be on PATH; use the absolute path, e.g. `/Users/<user>/.local/bin/claude`). Windows: the real `.exe`, e.g. `C:\nvm4w\nodejs\node_modules\@anthropic-ai\claude-code\bin\claude.exe`. Not the Git Bash path and not `claude.cmd` |
| CLAUDE_CONFIG_DIR path | `~/.claude-profiles/<slug>` (absolute path is fine too; the tested Vercel profile is `~/.claude-profiles/vercel`). Never `~/.claude` |
| Base URL | provider's Messages-compatible base URL, no `/v1` (see presets). For Vercel: `https://ai-gateway.vercel.sh/claude-code` |
| Model id | the one id you want everywhere. For the Vercel + DeepSeek setup: `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]` |

**Checkpoint 1 (before touching T3):** `cc-profile doctor <name> --full` ends with `RESULT: 0 fail`. This proves the key, URL and model id work outside T3, so any later failure is a T3 setup problem.

## 2A. Route A: the human clicks (Settings -> Providers -> Add provider -> Claude)

Wizard step 1: Label, Instance ID, optional accent color. Step 2: Binary path, CLAUDE_CONFIG_DIR path; leave auto-compact, idle compaction and launch arguments empty. Click **Add instance**. If the wizard says the CLI is "not detected on PATH", enter the full binary path.

On the instance page, **Environment -> Variables -> Add variable**. New rows default to *Sensitive, stored separately*; click the lock to make a row *Plain text*.

| Variable | Value | Lock |
|---|---|---|
| `ANTHROPIC_BASE_URL` | base URL | Sensitive |
| `ANTHROPIC_AUTH_TOKEN` | the human's key, typed by the human | Sensitive |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | the model id | Plain |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | the model id | Plain |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | the model id | Plain |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | `1` | Plain |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | `1` (Vercel only) | Plain |

Do not add `ANTHROPIC_MODEL` or `ANTHROPIC_API_KEY`. In **Models**: **Add custom model** with the model id, then **Disable all**.

## 2B. Route B: the agent writes the files (no UI clicking)

Use this when the human cannot or does not want to click through the screens. Order matters.

1. **Resolve the instance.** In `userdata\settings.json`, find the `providerInstances` key whose `driver` is `claudeAgent` and whose `displayName` is yours. If it does not exist, add one with the shape below (use the actual id everywhere after).
2. **Get the key without printing it.** Ask the human through your secret prompt with file delivery (a one-use file only your command reads). Do not ask in chat, do not echo it, do not put it in a command line argument.
3. **Back up** `settings.json` to `settings.json.bak-<date>`.
4. **Write the two secret files** into `userdata\secrets\`: raw UTF-8, **no trailing newline**, mode 600 where the OS supports it. The name is `provider-env-<b64(instanceId)>-<b64(ENV_NAME)>.bin`, where `b64` is URL-safe base64 **without padding** (`Buffer.from(s,'utf8').toString('base64url')` in Node, or `base64.urlsafe_b64encode(s.encode()).decode().rstrip('=')` in Python). Example for `claudeAgent_vercel`: `provider-env-Y2xhdWRlQWdlbnRfdmVyY2Vs-QU5USFJPUElDX0JBU0VfVVJM.bin` is the base URL and `provider-env-Y2xhdWRlQWdlbnRfdmVyY2Vs-QU5USFJPUElDX0FVVEhfVE9LRU4.bin` is the token. The file for the base URL contains the base URL; the file for the token contains only the key. This scheme is T3 0.1.17; on another version, prefer Route A and read the checker's warnings.
5. **Write the instance** in `settings.json` (keep every existing key; write the file atomically, UTF-8 without BOM). The two sensitive rows have an empty value and `valueRedacted: true`:

```json
"claudeAgent_vercel": {
  "driver": "claudeAgent",
  "displayName": "Vercel AI Gateway",
  "enabled": true,
  "environment": [
    {"name": "ANTHROPIC_BASE_URL", "value": "", "sensitive": true, "valueRedacted": true},
    {"name": "ANTHROPIC_AUTH_TOKEN", "value": "", "sensitive": true, "valueRedacted": true},
    {"name": "ANTHROPIC_DEFAULT_OPUS_MODEL", "value": "<model id>", "sensitive": false},
    {"name": "ANTHROPIC_DEFAULT_SONNET_MODEL", "value": "<model id>", "sensitive": false},
    {"name": "ANTHROPIC_DEFAULT_HAIKU_MODEL", "value": "<model id>", "sensitive": false},
    {"name": "CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT", "value": "1", "sensitive": false},
    {"name": "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY", "value": "1", "sensitive": false}
  ],
  "config": {
    "binaryPath": "<real claude binary>",
    "homePath": "<profile folder>",
    "customModels": ["<model id>"]
  }
}
```

Leave out the discovery variable for providers other than Vercel.

6. **Hide the models** (section 3).

**Checkpoint 2:** `python3 -I bin/t3-check --userdata <userdata folder>` from a clone of this repo. It checks the instance, the binary, the config folder, that both secret values exist (lengths only), the URL style, and the picker lists. Expect `RESULT: 0 fail`. A FAIL on "no stored value" is exactly the cause of the fake sign-in error.

## 3. Hide every other model

The picker shows a model if it is a custom model, or if it is not in `providerModelPreferences.<instanceId>.hiddenModels`. So **custom models are always visible and everything else must be listed as hidden**.

- Route A: **Models -> Disable all**.
- Route B: set `providerModelPreferences.<instanceId>.hiddenModels` to the 16 built-in ids below, **plus every model id the gateway returns** that is not yours, then set `modelOrder` to `["<model id>"]`.

Built-ins (T3 0.1.17): `claude-opus-5-6, claude-sonnet-5-6, claude-opus-5-5, claude-sonnet-5-5, claude-fable-5-2, claude-fable-5-1, claude-fable-5, claude-opus-5, claude-opus-4-8, claude-opus-4-7, claude-opus-4-6, claude-opus-4-5, claude-sonnet-5, claude-sonnet-4-6, claude-haiku-5-5, claude-haiku-4-5`

With `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1` the picker also lists every model the key can use (nine on one Vercel Token Pass key, 278 on another, 2027-01-02). They are not in the 16 built-ins, so list them too. The list is per key and changes over time: a model Vercel adds later will show up until its id is added (for example `claude-code/river/river-1-base[1m]` appeared and `t3-check --live` caught it). Re-run the checker with `--live` now and then. The hidden list also has to match the key on that machine, not a copy from another machine.

**Checkpoint 3:** `python3 -I bin/t3-check --userdata <userdata folder> --live`. The live stage calls the gateway's `/v1/models` with the stored key and fails if any returned model is neither custom nor hidden. Expect `RESULT: 0 fail`. Independent check: the T3 orchestrator tool `orchestrator_capabilities` lists the instance with exactly one model and no authentication warning.

## 4. Presets

| Preset | Base URL | Model id |
|---|---|---|
| Vercel AI Gateway | `https://ai-gateway.vercel.sh/claude-code` | `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]` (list what your key allows with `GET <base>/v1/models`; a Token Pass key only works for its own list. `...flash[1m]` and `...flash-1017[1m]` are other variants of the same family) |
| DeepSeek direct | `https://api.deepseek.com/anthropic` | check DeepSeek's current ids |

**Tested instance (Vercel + DeepSeek, 2027-01-02, T3 0.1.18):** instance id `claudeAgent_vercel_deepseek`, label `vercel`, `binaryPath` the absolute `claude` path, `homePath` `~/.claude-profiles/vercel` (absolute), `customModels` `["claude-code/deepseek/deepseek-v4.1-flash-1214[1m]"]`, env rows exactly as in 2B (base URL and token sensitive via secret files, three model vars = that id, `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1`, `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`), and `providerModelPreferences.claudeAgent_vercel_deepseek` with the 16 built-ins plus every id from that key's `/v1/models` except the custom model, and `modelOrder` `["claude-code/deepseek/deepseek-v4.1-flash-1214[1m]"]`.

**Upgrading an old Vercel instance:** a wrapper-based instance (e.g. `claude-vercel` shell script, `ANTHROPIC_API_KEY`, bare ids like `deepseek/deepseek-v4.1-flash` without the `claude-code/` prefix, an old home folder) is not this setup. Add the new instance with Route B, verify it with `t3-check --live` and the final check, then set `"enabled": false` on the old instance (and back up `settings.json` first). Leave the old files in place until the new one has answered.

## 5. Final check (cannot be skipped)

Open a **new** thread (an old thread keeps its old model), provider = yours, model = your custom model, and send `reply with the single word: ok`. Expected: `ok`. Report to the human: the checker's `RESULT:` line, the thread's answer, and every WARN.

The running T3 server reloads `settings.json` live, so no restart is needed after Route B. On a linked machine the check can be done with the orchestrator's `delegate_task` aimed at that environment with `providerInstanceId` and the model id, task `Reply with the single word: ok`; a pass reports the provider's answer and the executed model.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "Claude could not authenticate ... `claude auth login`" | The base URL and/or key have no stored value (hand-written instance without secret files, or a sensitive row left empty). Run `bin/t3-check`; fill the row in the UI or write the secret file (Route B step 4). Do not sign in |
| Provider missing | Instance disabled, wrong settings folder (Desktop vs standalone), or invalid JSON; run `bin/t3-check` |
| 401 | Key wrong, or it has a trailing newline/space/`Bearer ` prefix |
| 404 / model not found | Base URL has `/v1`, or the model id is wrong for the provider |
| 403 `RestrictedModelsError` | Token Pass key: use a model from its `/v1/models` list |
| Picker shows many models | Gateway discovery is on and the extra ids are not in `hiddenModels`; `bin/t3-check --live` lists them |
| Context-window warning | Missing `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1` |
| Wrong provider answers | A settings file in the thread's working folder overrides these variables; use a different working folder |
| The current thread still uses the old model | Start a new thread |
| T3 overwrote a hand edit | Edit while T3 runs only when you need to, write atomically, keep the backup; verify with the checker |
