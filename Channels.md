# Channels

TITAN supports 9 messaging channels.

## Always Active

### WebChat
Built-in web chat in Mission Control. No configuration needed.

## Cloud Channels

### Discord
```json
{ "channels": { "discord": { "enabled": true, "token": "BOT_TOKEN" } } }
```
Or set `DISCORD_TOKEN` env var.

### Telegram
```json
{ "channels": { "telegram": { "enabled": true, "token": "BOT_TOKEN" } } }
```

### Slack
```json
{ "channels": { "slack": { "enabled": true, "token": "BOT_TOKEN" } } }
```

### Google Chat
Configure with webhook URL or service account.

## Self-Hosted Channels

### WhatsApp
Via Baileys (WhatsApp Web). QR code pairing on first connect.
```json
{ "channels": { "whatsapp": { "enabled": true } } }
```
Optional dep: `@whiskeysockets/baileys`

### Matrix
Via matrix-js-sdk. Set `MATRIX_HOMESERVER_URL` env var.
```json
{ "channels": { "matrix": { "enabled": true, "token": "ACCESS_TOKEN" } } }
```

### Signal
Via signal-cli REST API. Set `SIGNAL_API_URL` and `SIGNAL_NUMBER` env vars.
```json
{ "channels": { "signal": { "enabled": true } } }
```

### MS Teams
Via incoming webhooks (send-only).
```json
{ "channels": { "msteams": { "enabled": true, "token": "WEBHOOK_URL" } } }
```

## DM Policies

Each channel supports `dmPolicy`: `pairing` (default), `open`, or `closed`.
