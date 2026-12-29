# T3 Code setup: add a profile as a T3 provider

**Agent instruction:** if someone says "follow `github.com/jovylle/claude-code-profiles/T3-SETUP.md`", do the steps below. First finish [SETUP.md](SETUP.md) steps 1-4 (CLI installed, one profile verified). Ask the human only for the API key and base URL. The human types the key into T3's own field; never put it in chat.

Result: a new provider in T3 Code (for example "Vercel AI Gateway" or "DeepSeek") that runs the Claude Code harness against your endpoint. Its model picker shows only your custom model, and Opus, Sonnet and Haiku requests all map to that one model.

Tested on T3 Code Desktop 0.1.13 / server 0.1.17 on Windows (labels read from the installed app). The wizard has not been clicked through live yet; if a label differs, match by the field names.

## How it works

T3 stores providers as *instances* under `providerInstances` in its `settings.json`. A `claudeAgent` instance has its own binary path, config folder (`homePath`) and environment variables. Secret values (the key) live in T3's secret store, not in `settings.json`, so the key must be entered in the T3 UI. Do not hand-edit `settings.json` unless the human says so.

Where `settings.json` is:
- T3 Desktop on Windows: `%USERPROFILE%\.t3-desktop\userdata\settings.json`
- Standalone `t3` server / macOS: `~/.t3/userdata/settings.json`

These can both exist with different content. Edit the one for the app you use.

## 1. Pick the values

| Field in T3 | Value |
|---|---|
| Label | e.g. `Vercel AI Gateway` |
| Instance ID | e.g. `claudeAgent_vercel` (letters, digits, `-`, `_`; start with a letter) |
| Binary path | macOS/Linux: output of `command -v claude`. Windows: the real `.exe`, e.g. `C:\nvm4w\nodejs\node_modules\@anthropic-ai\claude-code\bin\claude.exe`. Not the Git Bash path and not `claude.cmd` |
| CLAUDE_CONFIG_DIR path | `~/.claude-profiles/<slug>`. Overwrite the `~/.claude` placeholder so the default folder is never used |

## 2. Add the instance (Settings -> Providers -> Add provider -> Claude)

Wizard step 1: Label, Instance ID, optional accent color. Wizard step 2: Binary path, CLAUDE_CONFIG_DIR path; leave auto-compact, idle compaction and launch arguments empty. Click **Add instance**. The wizard has no env-var or custom-model fields; those come next on the instance page.

If the wizard says the CLI is "not detected on PATH", enter the full binary path from step 1.

On the instance page, open **Environment -> Variables -> Add variable**. New rows default to *Sensitive, stored separately*; click the lock to make a row *Plain text*.

| Variable | Value | Lock |
|---|---|---|
| `ANTHROPIC_BASE_URL` | provider's Messages-compatible base URL | Sensitive |
| `ANTHROPIC_AUTH_TOKEN` | the human's API key (typed by the human) | Sensitive |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | the model id | Plain |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | the model id | Plain |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | the model id | Plain |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | `1` | Plain |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | `1` (Vercel only) | Plain |

Do not add `ANTHROPIC_MODEL`; T3 passes the picker's model to the harness.

Then, in the **Models** section: **Add custom model** with the same model id.

## 3. Hide the built-in models

Same **Models** section: click **Disable all** (hides every built-in; custom models stay shown), or toggle each built-in to *Hidden from picker*. T3 stores this as `providerModelPreferences.<instanceId>.hiddenModels`. The 16 built-in ids it hides (checked against T3 0.1.17's model manifest):

`claude-opus-5-6, claude-sonnet-5-6, claude-opus-5-5, claude-sonnet-5-5, claude-fable-5-2, claude-fable-5-1, claude-fable-5, claude-opus-5, claude-opus-4-8, claude-opus-4-7, claude-opus-4-6, claude-opus-4-5, claude-sonnet-5, claude-sonnet-4-6, claude-haiku-5-5, claude-haiku-4-5`

If the instance shows disabled, click **Enable <label>**. Restart T3 if the provider does not appear.

## 4. Presets

| Preset | Base URL | Model id |
|---|---|---|
| Vercel AI Gateway | `https://ai-gateway.vercel.sh/claude-code` | `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]` (list what your key allows with `GET <base>/v1/models`; a Token Pass key only works for its own list) |
| DeepSeek direct | `https://api.deepseek.com/anthropic` | check DeepSeek's current ids |

## 5. Verify

1. New T3 thread, provider = your new one, model = your custom model.
2. Send: `reply with the single word: ok`. Expected: `ok`.

| Symptom | Cause |
|---|---|
| Provider missing | Instance disabled, or T3 not restarted |
| 401 | Key wrong or not entered as a sensitive variable |
| 404 / model not found | Base URL or model id wrong for the provider |
| 403 `RestrictedModelsError` | Token Pass key: use a model from its `/v1/models` list |
| Asks to log in | Auth token empty, or wrong CLAUDE_CONFIG_DIR path |
| Context-window warning | Missing `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1` |
| Wrong provider answers | A settings file in the thread's working folder overrides these variables; use a different working folder |
