# CLI Commands

```bash
titan <command> [options]
```

| Command | Description |
|---------|-------------|
| `titan gateway` | Start Gateway server (HTTP + WS + Dashboard) |
| `titan agent` | Standalone terminal agent |
| `titan send <msg>` | Send one message, get response |
| `titan onboard` | Interactive setup wizard |
| `titan doctor` | System health check |
| `titan model` | Model management (discover, alias, list) |
| `titan pairing` | Device pairing for channels |
| `titan agents` | List running agents |
| `titan skills` | List/create skills |
| `titan config` | View/edit configuration |
| `titan update` | Check for updates |
| `titan mesh` | Mesh networking (init, join, peers) |
| `titan graphiti` | Memory graph management |

## Slash Commands (In-Chat)

| Command | Description |
|---------|-------------|
| `/model [name]` | View or switch model |
| `/think [on\|off]` | Toggle extended thinking |
| `/usage` | Token usage and costs |
| `/compact` | Compact conversation context |
| `/verbose [on\|off]` | Toggle verbose output |
| `/reset` | Reset current session |
| `/new` | New conversation |
| `/status` | System status |
