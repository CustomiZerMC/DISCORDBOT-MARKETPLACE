# CustomiZer Marketplace Discord bot

Announces new packs of the [CustomiZer Marketplace](https://oreostudios.fr/czpackmarketplace.html) in Discord the moment they are published:

> **el211** posted a new resource **Wild Animals** for FREE! Go check it out at https://oreostudios.fr/czpackmarketplace.html?pack=wild_animals_pack

followed by an embed with the pack title (linking to the page), description, price, category, creator and its preview image.

Written in [OW](https://github.com/OW-Programing-Language/ow-lang), compiled natively with the LLVM backend (no JVM at run time), on [OWCord](https://github.com/OW-Programing-Language/OWCord)'s native transport.

## How it works

- Listens on the marketplace **bot websocket** (`wss://api.oreostudios.fr/api/v1/czmarket/bots`), authenticated with the `X-CZ-Bot-Key` header. It is separate from the game-server socket, and only the key in the backend's `MARKETPLACE_BOT_KEY` is accepted, so only the site owner can run a bot.
- When an admin approves a pack's first release, the site sends `{"type":"published","pack":{...}}` and the bot posts the message through Discord REST (`POST /channels/{id}/messages`, mentions disabled). Updates of a live pack are not announced again.
- Announced packs are stored in SQLite, so a restart never posts twice. After every (re)connection the bot reads the public catalog once and announces what was published while it was offline.
- On the very first start it records the packs that already exist without announcing them (set `ANNOUNCE_EXISTING=true` to announce them too).
- Keep-alive: text `ping` every 30 s; reconnects with backoff (2 s up to 60 s).
- Stays **online** on the Discord Gateway (OWCord native helpers): IDENTIFY with no intents and the status *Watching the CustomiZer Marketplace*, heartbeats at Discord's interval, a reconnect when an ACK is missing, RESUME after a drop and a new IDENTIFY when the session is invalid. Messages are posted over REST. Both sockets share one non-blocking loop.

## Configuration

Environment variables, see [.env.example](.env.example):

| Variable | |
|---|---|
| `DISCORD_BOT_TOKEN` | Bot token (required) |
| `DISCORD_CHANNEL_ID` | Announcement channel (required) |
| `MARKETPLACE_BOT_KEY` | Same value as the backend's `MARKETPLACE_BOT_KEY` (required) |
| `MARKETPLACE_SOCKET`, `MARKETPLACE_API`, `MARKETPLACE_PAGE` | Endpoints, default to oreostudios.fr |
| `BOT_DATABASE` | SQLite file, `/data/marketplace-bot.db` in Docker |
| `ANNOUNCE_EXISTING` | `true` to announce existing packs on the first start |

The bot needs **View Channel** and **Send Messages** in the announcement channel. It uses no privileged intents.

## Build and run

```sh
docker build -t marketplace-bot .
docker run -d --env-file .env -v marketplace-bot-data:/data marketplace-bot
```

The image build compiles the OW compiler at the pinned commit, installs the pinned dependencies (`owsystem`, `owcord`), runs every `tests/*.ow` natively and links the bot against the OW native system runtime (libcurl with WSS, SQLite, json-c). It is hosted on Coolify on the dedicated server.

Layout: `main.ow` (config and reconnect loop), `src/MarketSocket.ow` (bot websocket), `src/Catalog.ow` (catch-up), `src/Announce.ow` (message and Discord REST), `src/DiscordGateway.ow` (Gateway session), `src/Store.ow` (SQLite).
