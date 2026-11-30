# NovaBroadcast v3.0

An advanced multi-client Discord broadcast system built with discord.js v14. It sends normal messages or rich embeds to selected server members through slash commands, prefix commands, and interactive panels.

## Features

- **Multi-client broadcasts** — distribute recipients across the configured bot clients.
- **Normal messages and embeds** — embeds support a title, optional footer, optional link button, the sending bot's avatar, and the server icon thumbnail.
- **Configurable embed accent** — the embed accent uses `colors.main` from `config.json`.
- **Flexible recipients** — choose all members, online members (including idle and Do Not Disturb), offline members, or one member by ID or name.
- **Review before group broadcasts** — edit the message, review the target and recipient count, then confirm or cancel.
- **Live progress panel** — view processed, successful, and failed deliveries, elapsed time, estimated time remaining, and speed.
- **Optional broadcast reports** — send a report to `reportChannelId`, including failed recipients when available.
- **Control panel and status view** — use buttons to start broadcasts and view server and bot statistics.
- **Bot management commands** — generate invite links for secondary bots or make the configured bots leave the current server.
- **Transient login retry** — retry bot login after temporary network errors.

## Requirements

- Node.js 18 or later.
- One or more Discord bot tokens.
- A Discord server where the bots are members.
- Enable the **Server Members**, **Presence**, and **Message Content** privileged intents for the bot applications in the Discord Developer Portal.

## Installation

```bash
git clone https://github.com/lezard07/novabroadcast.git
cd novabroadcast
npm install
```

## Configuration

Edit `config.json` before starting. Replace the empty token values with your bot tokens, and replace the example server IDs with your own IDs.

```json
{
  "bot": {
    "tokens": [
      "",
      ""
    ],
    "activity": {
      "name": "Powered By Nova Realm™",
      "url": "https://www.twitch.tv/nochannel",
      "status": "idle"
    }
  },
  "server": {
    "guildId": "YOUR_SERVER_ID",
    "bcRoleId": "YOUR_BROADCAST_ROLE_ID",
    "reportChannelId": "YOUR_REPORT_CHANNEL_ID"
  },
  "colors": {
    "main": "#F2F3F5",
    "success": "#57F287",
    "warning": "#FEE75C",
    "error": "#ED4245",
    "canceled": "#5D5D5D"
  },
  "emojis": {
    "dot": "<:wdot:EMOJI_ID>",
    "person": "<:personne:EMOJI_ID>",
    "bot": "<:bot:EMOJI_ID>",
    "time": "<:time:EMOJI_ID>",
    "speed": "<a:fast:EMOJI_ID>",
    "right": "<:right:EMOJI_ID>",
    "less": "<:less:EMOJI_ID>",
    "cancel": "<:can:EMOJI_ID>",
    "msg": "<:msg:EMOJI_ID>",
    "emmsg": "<:emmsg:EMOJI_ID>",
    "members": "<:members:EMOJI_ID>",
    "online": "<a:true_:EMOJI_ID>",
    "offline": "<a:False:EMOJI_ID>",
    "done": "<:done:EMOJI_ID>",
    "broadcast": "<:ann:EMOJI_ID>",
    "search": "<:search:EMOJI_ID>",
    "pen": "<:pen:EMOJI_ID>"
  },
  "prefix": "+"
}
```

| Field | Description |
|-------|-------------|
| `bot.tokens` | One token for each bot client to run. Keep real tokens private. |
| `bot.activity.name`, `url`, `status` | Presence name, streaming URL, and online status. |
| `server.guildId` | The server the broadcast system is configured to use. |
| `server.bcRoleId` | Role required to use the broadcast commands and controls. |
| `server.reportChannelId` | Channel for broadcast reports. |
| `colors.main` | Accent color used by control panels and embed broadcasts. |
| `emojis` | Full Discord emoji strings used in the panels. |
| `prefix` | Prefix for text commands; the default is `+`. |

The embed color is configured through `colors.main`; there is no per-message color field in the embed modal. Discord displays an embed color as its accent stripe. The same `main` color is also used by the control panels.

## Running

```bash
npm start
```

## Commands

| Slash command | Prefix command | Action |
|--------------|----------------|--------|
| `/cp` | `+cp` | Open the control panel. |
| `/help` | `+help` | Show commands, broadcast features, and system information. |
| `/add` | `+add` | Generate invite links for secondary bots. The links request Administrator permission. |
| `/left` | `+left` | Make all configured bots leave the current server. |

Commands and broadcast controls are restricted to members with the configured `bcRoleId` role.

## Sending a broadcast

1. Run `/cp` or `+cp` and click **Broadcast**.
2. Enter the message. You can edit it again before confirming a group broadcast.
3. Choose **Normal** or **Embed**. For an embed, enter a title and optionally add footer text or a link button.
4. Choose **All Members**, **Online**, **Offline**, or **Personne** to send to one member by ID or exact username/display name. If a name matches multiple members, use the member's ID.
5. For a group target, review the recipient count and click **Confirm** to start, or **Cancel** to stop.

The online filter includes online, idle, and Do Not Disturb members. A single-member send is delivered directly to the selected member.

## Project structure

```text
novabroadcast/
├── src/
│   ├── commands/
│   │   ├── prefix/             # +cp, +help, +add, +left
│   │   └── slash/              # /cp, /help, /add, /left
│   ├── core/
│   │   ├── BroadcastEngine.js  # DM payloads, delivery, progress, and reports
│   │   ├── CommandRouter.js    # Buttons, modals, targets, and broadcast sessions
│   │   ├── Connection.js       # Retry handling for temporary login errors
│   │   └── Toolkit.js          # Shared UI builders, logging, and helpers
│   └── events/
│       └── ready.js            # Bot presence setup
├── config.json
├── package.json
├── package-lock.json
└── index.js
```

## Support

Join our Discord server for help and updates: [Nova Realm™](https://discord.gg/XrEGeZQFDP)
