# PedroBot — Plugin-Gateway Discord Bot

A standalone, plugin-first Discord bot shell. The bot handles Discord infrastructure — login, slash command registration, event dispatch, and graceful shutdown. All functionality is provided by independently-developed plugins that the bot discovers and loads at runtime.

This architecture means the bot is not coupled to any specific use case. Drop a plugin into `plugins/` and it is available on next start. Remove it and nothing breaks. The bot itself has zero slash commands out of the box.

---

## What This Project Is

The bot shell is a runtime, not an application. It provides:

- Discord client lifecycle (login, reconnect, graceful shutdown via `SIGINT`/`SIGTERM`)
- Plugin discovery and loading in two formats:
  - **Directory format** — `plugins/my-plugin/` containing `dist/index.js` (development workflow)
  - **Single-file format** — `plugins/my-plugin.plugin.js` (distribution format, built with esbuild)
- Slash command registration and routing to the correct plugin handler
- Discord event dispatch to all plugins that subscribed to a given event
- Per-plugin config isolation via `bot.config.json`
- Graceful handling of bad plugins — a plugin that fails to load or throws on startup is skipped with a warning; the bot continues

The bot does **not** provide:
- Plugin-to-plugin communication (plugins are isolated by design)
- Runtime plugin hot-reload (restart the bot to apply plugin changes)
- Any built-in slash commands or event handlers

---

## Quick Start

**Prerequisites:** Node.js 18+, a Discord application with a bot token from the [Discord Developer Portal](https://discord.com/developers/applications).

```bash
# 1. Install dependencies
npm install

# 2. Configure
cp bot.config.example.json bot.config.json
# Edit bot.config.json — fill in token, clientId, and at least one guildId for development

# 3. Build
npm run build

# 4. Start
node dist/index.js
```

The bot scans `plugins/` on startup, loads all valid plugins (skipping any listed in `plugins.exclude`), registers slash commands with Discord, and logs in.

---

## Project Structure

```
pedro-bot/
├── src/
│   ├── core/
│   │   ├── Bot.ts              # discord.js client lifecycle — the main orchestrator
│   │   ├── PluginLoader.ts     # discovers and loads plugins (both formats)
│   │   ├── CommandRegistry.ts  # collects + registers slash commands; routes interactions
│   │   ├── EventDispatcher.ts  # routes Discord events to subscribed plugins
│   │   └── ConfigManager.ts    # loads and validates bot.config.json
│   ├── types/
│   │   └── plugin.types.ts     # BotPlugin interface and all related types
│   └── index.ts                # entry point
│
├── plugins/                    # Plugin drop zone
│   └── utility/                # Built-in example and test plugin (TypeScript directory format)
│
├── bot.config.json             # Runtime config — git-ignored (contains bot token)
├── bot.config.example.json     # Safe template — committed to source control
├── docs/
│   ├── ARCHITECTURE.md         # How the bot shell works internally
│   ├── PLUGIN_CONTRACT.md      # Plugin API specification
│   └── PLUGIN_GUIDE.md         # Step-by-step guide to building a plugin
├── package.json
├── tsconfig.json
└── README.md                   # This file
```

---

## Documentation

| File | Purpose |
|------|---------|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Internal design — how the bot shell works, plugin lifecycle, event flow |
| [PLUGIN_CONTRACT.md](docs/PLUGIN_CONTRACT.md) | The plugin API specification — every interface, type, and behavioral guarantee |
| [PLUGIN_GUIDE.md](docs/PLUGIN_GUIDE.md) | Step-by-step walkthrough of building a plugin from scratch |

---

## Configuration

Copy `bot.config.example.json` to `bot.config.json` and fill in your values. `bot.config.json` is git-ignored — never commit it.

```json
{
  "discord": {
    "token": "YOUR_BOT_TOKEN",
    "clientId": "YOUR_APPLICATION_CLIENT_ID",
    "guildIds": ["YOUR_DEV_GUILD_ID"]
  },
  "plugins": {
    "exclude": [],
    "config": {
      "utility": {}
    }
  }
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `discord.token` | Yes | Bot token from the Discord Developer Portal |
| `discord.clientId` | Yes | Application client ID (not the bot user ID) |
| `discord.guildIds` | No | Guild IDs for instant slash command registration during development. Leave empty (`[]`) for global registration — note that global registration can take up to one hour to propagate |
| `plugins.exclude` | No | Array of plugin `manifest.id` values to skip at startup |
| `plugins.config` | No | Per-plugin config sections, keyed by plugin `manifest.id` |

---

## Plugin Formats

Plugins can be loaded in two formats. Both are discovered automatically from the `plugins/` directory.

### Directory format (development)

A subdirectory with a compiled entry point:

```
plugins/
└── my-plugin/
    └── dist/
        └── index.js    ← compiled output; bot loads this
```

This is the format used when actively developing a plugin. The plugin project lives in its own directory with its own `package.json` and TypeScript source.

### Single-file format (distribution)

A single bundled `.plugin.js` file directly in `plugins/`:

```
plugins/
└── my-plugin.plugin.js    ← esbuild output; bot loads this
```

Built with esbuild from the plugin's TypeScript source. No custom compiler required. Drop the file in and the bot loads it on next start. This is the recommended distribution format.

Both formats are loaded identically — the distinction is only in how they are discovered on disk.

---

## Creating a Plugin

See [PLUGIN_GUIDE.md](docs/PLUGIN_GUIDE.md) for a complete walkthrough.

The short version:

1. Create a TypeScript project in `plugins/your-plugin/`
2. Implement a `BotPlugin` object and export it as the default export
3. Add a build script using esbuild that outputs `dist/your-plugin.plugin.js`
4. Drop the file (or directory) into `plugins/` — the bot loads it on next start

See [PLUGIN_CONTRACT.md](docs/PLUGIN_CONTRACT.md) for the full interface specification.
