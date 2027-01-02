# claude-code-profiles

Run Claude Code on any Anthropic-compatible endpoint (DeepSeek first) with your own API key, as one or many isolated instances.

Start here: **[SETUP.md](SETUP.md)**. To also add it as a T3 Code provider: **[T3-SETUP.md](T3-SETUP.md)**. It is written so another agent can follow it directly.

Verified end to end on the Vercel AI Gateway + DeepSeek setup (`claude-code/deepseek/deepseek-v4.1-flash-1214[1m]`) on Windows (T3 Desktop 0.1.13 / server 0.1.17, 2026-12-30) and on macOS with headless `t3 serve` 0.1.18 (three machines, 2027-01-02: profile doctor `--full`, T3 Route B, `t3-check --live`, and a real new-thread reply all passed).

## Give this to an agent

> Follow https://github.com/jovylle/claude-code-profiles/blob/main/SETUP.md
> Set up a profile for `<provider>` at `<compatible base URL>`. Ask me for the API key only when the guide says to.

For T3 Code, add: "Then follow https://github.com/jovylle/claude-code-profiles/blob/main/T3-SETUP.md". Never paste the key into the message; the agent asks for it through a secret prompt.

## Built-in checks

Every step in the guides ends with a checkpoint, so the agent catches a problem where it happens.

| Command | Checks |
|---|---|
| `cc-profile doctor <name>` | profile file, URL style, key shape (length only), model ids, isolation, then `GET /v1/models` and a tiny `POST /v1/messages` against the endpoint |
| `cc-profile doctor <name> --full` | the above plus a real CLI call from a neutral folder |
| `python3 -I bin/t3-check [--live]` | a T3 provider instance: binary, config folder, stored secrets, URL, model picker lists, and with `--live` that every gateway model is hidden |

Each prints PASS / WARN / FAIL with a `fix:` line, never prints the key, and exits non-zero on a FAIL.
