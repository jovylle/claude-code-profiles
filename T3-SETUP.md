# T3 Code setup: add a profile as a T3 provider

**Agent instruction:** if someone says "follow `github.com/jovylle/claude-code-profiles/T3-SETUP.md`", do the steps below. First finish [SETUP.md](SETUP.md) steps 1-4 (CLI installed, one profile verified). Ask the human only for the API key and base URL, and have them paste the key into T3's own secret field, never into chat.

Result: a new provider in T3 Code (for example "DeepSeek") that runs the Claude Code harness against your endpoint. Its model picker shows only your custom model. Opus, Sonnet and Haiku requests are all mapped to that one model (for now `deepseek-v4.1-flash`).

## How it works

T3 stores providers as *instances* in `~/.t3/userdata/settings.json` under `providerInstances`. An instance with `driver: "claudeAgent"` can have its own environment variables, its own `homePath` (config folder) and its own `customModels`. Secret values (the key, and any variable marked sensitive) live in T3's secret store, not in `settings.json`. So the key must be entered through T3's UI, not written into the file by a script.

## 1. Pick the values

| Field | Value |
|---|---|
| Instance id / name | `claudeAgent_<slug>` e.g. `claudeAgent_deepseek`; display name "DeepSeek" |
| Binary path | output of `command -v claude` |
| Home path | `~/.claude-profiles/<slug>` (isolated; never your default `~/.claude`) |
| Custom model | `deepseek-v4.1-flash` |

## 2. Add the instance (T3 Code: Settings -> Providers -> add a Claude instance)

Set the environment variables below. Mark the first two **sensitive**.

| Variable | Value |
|---|---|
| `ANTHROPIC_BASE_URL` | the provider's Messages-compatible base URL (see [SETUP.md providers table](SETUP.md#providers)) |
| `ANTHROPIC_AUTH_TOKEN` | the human's API key |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `deepseek-v4.1-flash` |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `deepseek-v4.1-flash` |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `deepseek-v4.1-flash` |
| `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT` | `1` |

Then add `deepseek-v4.1-flash` under custom models, and enable the instance.

## 3. Hide the built-in models

In the instance's model list, hide every default model so only `deepseek-v4.1-flash` remains. T3 stores this as `providerModelPreferences.<instanceId>.hiddenModels`. The list to hide (add new ids as T3 ships them):

`claude-opus-5-6, claude-sonnet-5-6, claude-opus-5-5, claude-sonnet-5-5, claude-fable-5-2, claude-fable-5-1, claude-fable-5, claude-opus-5, claude-opus-4-8, claude-opus-4-7, claude-opus-4-6, claude-opus-4-5, claude-sonnet-5, claude-sonnet-4-6, claude-haiku-5-5, claude-haiku-4-5`

Do not hide `deepseek-v4.1-flash`.

## 4. Resulting `settings.json` shape (non-secret part, for checking)

```json
"providerInstances": {
  "claudeAgent_deepseek": {
    "driver": "claudeAgent",
    "displayName": "DeepSeek",
    "enabled": true,
    "config": {
      "binaryPath": "/path/to/claude",
      "homePath": "~/.claude-profiles/deepseek",
      "customModels": ["deepseek-v4.1-flash"]
    }
  }
},
"providerModelPreferences": {
  "claudeAgent_deepseek": { "hiddenModels": ["claude-opus-5-6", "..."], "modelOrder": [] }
}
```

The `environment` array sits beside `config` in the real file, with sensitive values redacted. Do not hand-edit the secret values. Back up the file before any manual edit, and quit T3 first.

## 5. Verify

1. Open a new T3 thread and choose provider **DeepSeek**, model `deepseek-v4.1-flash`.
2. Send: `reply with the single word: ok`.
3. Expected: `ok`. Picking "Opus", "Sonnet" or "Haiku" in the harness must also hit the same model.

| Symptom | Cause |
|---|---|
| Provider missing | Instance disabled, or T3 not restarted |
| 401 | Key wrong or not saved as sensitive env |
| 404 / model not found | Base URL or model id wrong for the provider |
| Asks to log in | `ANTHROPIC_AUTH_TOKEN` empty, or the wrong `homePath` |
| Context-window warning for the model | Missing `CLAUDE_CODE_DISABLE_UNKNOWN_MODEL_WINDOW_ENFORCEMENT=1` |

## Vercel preset

For Vercel AI Gateway use base URL `https://ai-gateway.vercel.sh/claude-code` and a model id from that key's `GET <base>/v1/models` list. Vercel carries DeepSeek V4.1 Flash as `claude-code/deepseek/deepseek-v4.1-flash-1214[1m]` (worked in a 2026-12-30 test). Use it for the three default-model variables and for the custom model, and hide the built-ins as in step 3. A Token Pass key only works for models on its own list.

Also set `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY=1`. Keep the working folder of T3 threads away from folders that hold their own settings file for the CLI, since a settings file in the working directory can override these variables.

## Status

Derived from a working instance on the author's machine (same fields). The exact UI labels in Settings were not re-checked; if a label differs, match by the field names above.
