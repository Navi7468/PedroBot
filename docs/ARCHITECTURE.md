# Architecture

This document describes how the bot shell works internally. It is intended for contributors to the shell itself and for plugin authors who want to understand the runtime environment their plugin operates in.

---

## Core Principle

The bot is a runtime, not an application. It provides infrastructure — Discord connection management, plugin loading, command routing, event dispatch. Every piece of user-facing functionality lives in a plugin.

This means:
- The bot has no slash commands of its own
- The bot has no opinions about what commands do
- The bot does not communicate with any external service
- Adding or removing a plugin does not change the bot shell code

---

## Startup Sequence

```
index.ts
  └── Bot.start()
        ├── ConfigManager.load()          — read and validate bot.config.json
        ├── PluginLoader.loadAll()         — discover and load all plugins
        │     ├── scan plugins/ directory
        │     ├── load each valid plugin (both formats)
        │     └── call plugin.onLoad(context) for each
        ├── CommandRegistry.register()     — collect commands from all plugins
        │     └── POST to Discord REST API
        ├── EventDispatcher.attach()       — attach Discord event listeners
        └── client.login(token)            — connect to Discord Gateway
```

After login, the bot is idle. It wakes only when Discord delivers an event (interaction, message, reaction, etc.).

---

## Layers

```
index.ts                    ← entry point; wires everything together, handles SIGINT/SIGTERM

Bot.ts                      ← orchestrator; owns the discord.js Client; drives startup/shutdown

  ConfigManager.ts          ← reads bot.config.json; validates required fields
  PluginLoader.ts           ← discovers plugins; validates and loads them; calls onLoad()
  CommandRegistry.ts        ← collects SlashCommandDefinitions; registers with Discord REST
  EventDispatcher.ts        ← attaches Client event listeners; fans out to plugin handlers

plugin.types.ts             ← BotPlugin, PluginManifest, PluginContext, etc. (no runtime code)
```

Each layer has a single responsibility. `Bot.ts` is the only component that touches `discord.js Client` directly and passes it to the other components as needed.

---

## Plugin Lifecycle

Each plugin goes through the following lifecycle stages:

```
1. Discovery     — PluginLoader scans plugins/ and finds a candidate (dir or .plugin.js file)
2. Validation    — default export is checked against the BotPlugin interface (manifest required)
3. onLoad()      — plugin receives its PluginContext; may perform async setup (e.g. read config)
4. Registration  — CommandRegistry collects plugin.commands[]
5. Attachment    — EventDispatcher registers plugin.events handlers on the discord.js Client
6. Active        — plugin handles commands and events until shutdown
7. onUnload()    — called on SIGINT/SIGTERM; plugin may clean up (close connections, flush state)
```

If any step from 1–3 throws or returns a rejected promise, that plugin is **skipped** with a warning. The bot continues loading remaining plugins. A bad plugin cannot crash the bot at startup.

If a plugin's command handler or event handler throws at runtime, the error is caught and logged. The bot continues running.

---

## Plugin Formats

The bot supports two plugin formats, both loaded via Node's dynamic `import()`.

### Directory format

```
plugins/
└── my-plugin/
    └── dist/
        └── index.js
```

The bot looks for `dist/index.js` inside the directory. If not found, it tries `index.js` directly (useful for pre-built or JavaScript-only plugins).

This format is used during active plugin development. The plugin project has its own TypeScript source in `src/` and compiles to `dist/`.

### Single-file format

```
plugins/
└── my-plugin.plugin.js
```

Any file in `plugins/` root matching `*.plugin.js` is treated as a plugin. This file is a complete self-contained bundle built by esbuild from the plugin's TypeScript source.

This is the recommended distribution format. To share or deploy a plugin, share the `.plugin.js` file. No directory structure, no dependencies to install.

### Format detection order

When scanning `plugins/`:
1. Subdirectories → loaded as directory-format plugins
2. `*.plugin.js` files → loaded as single-file plugins
3. Everything else is ignored

Both formats are loaded identically after discovery. There is no runtime difference.

---

## Command Routing

Slash commands are collected from all loaded plugins during startup and registered with the Discord REST API in a single batch. After registration, the bot listens for `interactionCreate` events.

When an interaction arrives:
1. `CommandRegistry` checks the interaction's `commandName`
2. The matching `SlashCommandDefinition.execute(interaction)` is called
3. If no matching handler is found, the interaction is replied to with a generic error message

Commands are registered per-guild (if `guildIds` is non-empty in config) or globally. Guild registration is instant; global registration takes up to one hour. Use per-guild registration during development.

If two plugins register a command with the same name, the second one wins and a warning is logged. Avoid name collisions by namespacing commands (e.g. `mcmanager-status` rather than `status`).

---

## Event Dispatch

Each plugin may export an `events` object mapping Discord event names to handler functions:

```typescript
events: {
  messageCreate: (message) => { /* ... */ },
  messageReactionAdd: (reaction, user) => { /* ... */ },
}
```

`EventDispatcher` attaches one listener per event type per plugin to the discord.js `Client`. Each listener is independent — if plugin A and plugin B both handle `messageCreate`, both handlers are called for every message.

**No filtering is done by the bot.** Plugins are responsible for filtering events that are relevant to them (e.g. ignoring messages from bots, checking guild IDs, etc.).

---

## Config Isolation

`bot.config.json` has a `plugins.config` section keyed by plugin `manifest.id`:

```json
{
  "plugins": {
    "config": {
      "my-plugin": { "apiUrl": "https://..." }
    }
  }
}
```

Each plugin receives only its own config section (or `undefined` if not present) via `PluginContext.config`. Plugins cannot read each other's config. The type is `unknown` — plugins are expected to validate and cast it internally.

---

## Plugin Isolation

Plugins do **not** communicate with each other directly. There is no shared plugin registry, no inter-plugin event bus, no way for plugin A to call a method on plugin B.

This is intentional. It keeps plugins independently deployable and prevents tight coupling between unrelated functionality.

If two features need to share state, they belong in the same plugin, not in two separate plugins with a bridge.

---

## PluginContext

Each plugin receives a `PluginContext` when `onLoad()` is called:

```typescript
interface PluginContext {
  config: unknown;       // this plugin's config section from bot.config.json
  logger: PluginLogger;  // namespaced logger — prefix: [plugin-id]
}
```

`PluginContext` does **not** expose the raw `discord.js Client`. Plugins interact with Discord entirely through the commands and events they register. This prevents plugins from attaching arbitrary global event listeners, making API calls outside of their registered handlers, or interfering with other plugins' Discord interactions.

If a future use case genuinely requires direct client access, this can be revisited — but the bar for that is high.

---

## Graceful Shutdown

On `SIGINT` or `SIGTERM`:
1. `Bot.stop()` is called
2. Each plugin's `onUnload()` is called in parallel
3. The discord.js client is destroyed
4. The process exits

`onUnload()` is optional. If a plugin does not export it, it is skipped. Plugins that hold open connections (e.g. to an external API) should use `onUnload()` to close them cleanly.

---

## Technology Choices

| Choice | Rationale |
|--------|-----------|
| **discord.js v14** | Current stable; TypeScript support is first-class; covers Discord API v10 |
| **Node.js 18+** | Native `fetch`, `import()`, top-level `await` |
| **ESM modules** | Aligns with discord.js v14 and esbuild defaults; cleaner dynamic imports |
| **esbuild** | Used by plugins to build single-file bundles — fast, zero-config for the common case |
| **TypeScript strict mode** | Prevents the class of bugs most likely in a plugin-loading system (nullability, unknown types) |
| **No plugin framework library** | Keeps the shell minimal and dependency-free; the plugin contract is defined by types, not a library |
