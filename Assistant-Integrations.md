# Choose an assistant reading

Open **Workspace → Integrations** to see two independent sources of information. A working session feed does not mean account usage polling is enabled, or vice versa.

| What you want on the panel | What to set up |
| --- | --- |
| Context or activity for an OpenCode session | Follow the [OpenCode V2 plugin setup](https://github.com/jschraub/fw16-ledmatrix/blob/main/docs/INTEGRATIONS.md#opencode-v2-producer). It publishes local session metadata, not conversation text. |
| OpenAI five-hour or weekly account usage | Follow [account usage setup for Linux](https://github.com/jschraub/fw16-ledmatrix/blob/main/docs/INTEGRATIONS.md#account-usage-windows-linux). Polling is opt-in and uses a supported existing login. |
| Claude Code session context or activity | See the [Claude helper setup](https://github.com/jschraub/fw16-ledmatrix/blob/main/docs/INTEGRATIONS.md#claude-code-rust-helper). Claude integration has fixture coverage; it hasn’t been qualified in a live Linux session. |

After setup, check the source status in **Integrations**, then select the corresponding content in your panel layout and save. If a usage window says **Unavailable**, it does not mean 0%. A provider can supply a weekly reading without supplying a five-hour one. A missing or expired pinned session stays blank rather than silently switching sessions.
