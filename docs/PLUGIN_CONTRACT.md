# Plugin Contract

This document is the authoritative specification for the plugin API. Any plugin that conforms to this contract will load and run correctly in the bot shell. Nothing outside this document is guaranteed to be stable.

---

## Overview

A plugin is a JavaScript/TypeScript module that exports a single `BotPlugin` object as its **default export**. The bot shell discovers the module, validates the export, and drives the plugin through its lifecycle.

```typescript
// Minimal valid plugin
import type { BotPlugin } from '../types/plugin.types';

const plugin: BotPlugin = {
  manifest: {
    id: 'my-plugin',
    name: 'My Plugin',
    version: '1.0.0',
    description: 'Does something useful.',
  },
};

export default plugin;
```

---

## Types Reference

### `PluginManifest`

Metadata about the plugin. Required — the bot uses `id` for config lookup, logging, and the exclusion list.

```typescript
interface PluginManifest {
  /** Unique slug. Used as config key and in the exclude list. Lowercase, hyphens only. */
  id: string;

  /** Human-readable name shown in logs. */
  name: string;

  /** Semver string, e.g. '1.0.0'. */
  version: string;

  /** Short description. One sentence. */
  description: string;

  /** Optional author name or handle. */
  author?: string;

  /**
   * Optional minimum bot shell version this plugin requires.
   * If present and the shell version is below this, the plugin is skipped with a warning.
   * Semver string, e.g. '1.0.0'.
   */
  minBotVersion?: string;
}
```

**Constraints:**
- `id` must be unique across all loaded plugins. If two plugins have the same `id`, the second one loaded wins and a warning is logged.
- `id` should match the plugin's directory name or file name (without `.plugin.js`) for clarity, but this is a convention, not enforced.

---

### `PluginContext`

Passed to `onLoad()`. Provides the plugin with its config section and a namespaced logger.

```typescript
interface PluginContext {
  /**
   * This plugin's config section from bot.config.json (plugins.config[manifest.id]).
   * Type is unknown — validate and cast it inside onLoad().
   * Undefined if no config section is present for this plugin.
   */
  config: unknown;

  /** Logger namespaced to this plugin. All output is prefixed with [plugin-id]. */
  logger: PluginLogger;
}
```

**`PluginContext` does not expose the discord.js `Client`**. Plugins interact with Discord only through registered commands and events. See [ARCHITECTURE.md](ARCHITECTURE.md) for the reasoning.

---

### `PluginLogger`

A simple logger provided by the shell. All output is prefixed with `[plugin-id]` automatically.

```typescript
interface PluginLogger {
  info(message: string, ...args: unknown[]): void;
  warn(message: string, ...args: unknown[]): void;
  error(message: string, ...args: unknown[]): void;
  debug(message: string, ...args: unknown[]): void;
}
```

Prefer `context.logger` over `console.log` inside plugins — it keeps log output consistent and clearly attributed.

---

### `BotPlugin`

The root interface. This is the shape of the default export.

```typescript
interface BotPlugin {
  /** Required. Metadata about this plugin. */
  manifest: PluginManifest;

  /**
   * Called after the plugin is loaded and validated, before the Discord client logs in.
   * Use this for async setup: read config, open connections, validate required fields.
   *
   * If this throws or rejects, the plugin is skipped. The bot continues.
   */
  onLoad?: (context: PluginContext) => Promise<void> | void;

  /**
   * Called on SIGINT/SIGTERM before the bot shuts down.
   * Use this to clean up: close connections, flush in-memory state.
   * Optional — omit if the plugin has nothing to clean up.
   */
  onUnload?: () => Promise<void> | void;

  /**
   * Slash commands this plugin provides.
   * Collected at startup, registered with Discord REST, and routed back to execute() on interaction.
   */
  commands?: SlashCommandDefinition[];

  /**
   * Discord event handlers this plugin subscribes to.
   * Keyed by discord.js ClientEvents name.
   */
  events?: DiscordEventHandlers;
}
```

---

### `SlashCommandDefinition`

Wraps a discord.js `SlashCommandBuilder` with an `execute` handler.

```typescript
interface SlashCommandDefinition {
  /**
   * The command definition — built with discord.js SlashCommandBuilder.
   * Provides the name, description, and options sent to Discord.
   */
  data: SlashCommandBuilder | Omit<SlashCommandBuilder, 'addSubcommand' | 'addSubcommandGroup'>;

  /**
   * Called when a user invokes this slash command.
   * @param interaction — the discord.js ChatInputCommandInteraction
   */
  execute: (interaction: ChatInputCommandInteraction) => Promise<void> | void;
}
```

**Constraints:**
- Command names must be lowercase, 1–32 characters, no spaces (Discord requirement).
- Two plugins registering the same command name: the second one wins; a warning is logged. Avoid collisions by prefixing with your plugin id where needed.
- Respond to every interaction. Failing to reply (or defer + followUp) will result in Discord showing "The application did not respond."

---

### `DiscordEventHandlers`

A map of Discord event names to handler functions. The key type is derived from discord.js `ClientEvents`.

```typescript
type DiscordEventHandlers = {
  [K in keyof ClientEvents]?: (...args: ClientEvents[K]) => void;
};
```

**Example:**

```typescript
events: {
  messageCreate: (message) => {
    if (message.author.bot) return;
    // handle message
  },
  messageReactionAdd: (reaction, user) => {
    // handle reaction
  },
}
```

**Important:** The bot attaches each handler directly to the discord.js `Client`. Handlers receive the same arguments discord.js passes to `client.on(event, handler)`. See the [discord.js documentation](https://discord.js.org/) for the argument types per event.

Plugins are responsible for filtering events. The bot does not filter by guild, channel, or any other criteria before calling a plugin's handler.

---

## Behavioral Guarantees

These are promises the bot shell makes to all plugins:

| Guarantee | Details |
|-----------|---------|
| `onLoad()` is called before `client.login()` | Plugins finish their async setup before any Discord events arrive |
| `onLoad()` context is stable | `context.config` and `context.logger` do not change after `onLoad()` returns |
| Config is isolated | A plugin only receives its own `plugins.config[id]` section — never another plugin's |
| Errors in `onLoad()` are caught | The bot continues loading other plugins; the failing plugin is skipped |
| Errors in command/event handlers are caught | The bot continues running; the error is logged |
| `onUnload()` is called before process exit | Plugins have a chance to clean up before shutdown |
| Logger prefix | All output via `context.logger` is prefixed with `[plugin-id]` |

---

## What Is NOT Guaranteed

- **Load order**: Plugins may be loaded in any order. Do not assume plugin A is loaded before plugin B.
- **Plugin-to-plugin communication**: There is no shared registry, no inter-plugin events, no way to reference another plugin. Plugins are fully isolated.
- **Client access**: `PluginContext` does not expose the discord.js `Client`. If you need something the context does not provide, open an issue on the bot shell repository to discuss extending `PluginContext`.
- **Hot reload**: Adding or removing a plugin requires a bot restart.
- **Persistent storage**: The shell provides no storage layer. Plugins are responsible for their own persistence (files, databases, etc.).

---

## Versioning

The plugin contract follows semver. Breaking changes to `BotPlugin`, `PluginManifest`, `PluginContext`, `SlashCommandDefinition`, or `DiscordEventHandlers` will increment the bot shell's **major version**.

Additive changes (new optional fields, new `PluginContext` properties) will increment the **minor version**. Use `minBotVersion` in your manifest if your plugin depends on a field added in a specific minor version.

---

## Example: Minimal Plugin

```typescript
import type { BotPlugin } from '../../src/types/plugin.types';
import { SlashCommandBuilder } from 'discord.js';

const plugin: BotPlugin = {
  manifest: {
    id: 'hello',
    name: 'Hello Plugin',
    version: '1.0.0',
    description: 'Responds to /hello.',
    author: 'your-name',
  },

  async onLoad(context) {
    context.logger.info('Hello plugin loaded.');
    // Optionally read context.config here
  },

  commands: [
    {
      data: new SlashCommandBuilder()
        .setName('hello')
        .setDescription('Say hello.'),
      async execute(interaction) {
        await interaction.reply('Hello from the plugin!');
      },
    },
  ],
};

export default plugin;
```

For a complete example, see the `utility` plugin in the `plugins/utility/` directory.
