# Plugin Development Guide

This guide walks through building a complete plugin from scratch. By the end you will have a working plugin that registers slash commands, handles Discord events, reads its config section, and builds to a single distributable file.

**Prerequisite:** Read [PLUGIN_CONTRACT.md](PLUGIN_CONTRACT.md) first — this guide assumes you know what `BotPlugin`, `PluginManifest`, and `PluginContext` are.

---

## What You'll Build

A small plugin called `example` with:
- `/greet [user]` — greets a user (demonstrates a slash command with an option)
- `/roll [sides]` — rolls a dice (demonstrates integer options)
- A `messageCreate` handler that logs messages from a configured channel (demonstrates event handling + config)

---

## Step 1 — Create the Plugin Directory

Plugins live in the bot's `plugins/` directory. Create a subdirectory for your plugin:

```
plugins/
└── example/
    ├── src/
    │   └── index.ts
    ├── package.json
    └── tsconfig.json
```

---

## Step 2 — `package.json`

```json
{
  "name": "bot-plugin-example",
  "version": "1.0.0",
  "description": "Example plugin",
  "type": "module",
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --format=esm --outfile=dist/example.plugin.js --external:discord.js"
  },
  "devDependencies": {
    "typescript": "^5.0.0",
    "esbuild": "^0.20.0",
    "discord.js": "^14.0.0"
  }
}
```

A few things to note:
- `--bundle` — bundles all your source files and dependencies into a single output file
- `--external:discord.js` — excludes discord.js from the bundle; the bot shell provides it at runtime, so bundling it again would waste space and potentially cause version conflicts
- `--outfile=dist/example.plugin.js` — the `.plugin.js` extension is how the bot identifies single-file plugins

---

## Step 3 — `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

---

## Step 4 — Write the Plugin (`src/index.ts`)

> **Import path note:** `../../src/types/plugin.types` works because this example assumes the plugin lives inside the bot's repository. Once `pedro-bot-plugin-types` is published, plugin authors will install it as a dev dependency (`npm install --save-dev pedro-bot-plugin-types`) and import from the package name instead of a relative path.

```typescript
import type { BotPlugin, PluginContext, PluginLogger } from '../../src/types/plugin.types';
import { SlashCommandBuilder, ChatInputCommandInteraction } from 'discord.js';

// ------------------------------------------------------------------
// Config shape — define what you expect in bot.config.json
// ------------------------------------------------------------------
interface ExampleConfig {
  watchedChannelId?: string;
}

function parseConfig(raw: unknown): ExampleConfig {
  if (typeof raw !== 'object' || raw === null) return {};
  const c = raw as Record<string, unknown>;
  return {
    watchedChannelId: typeof c.watchedChannelId === 'string' ? c.watchedChannelId : undefined,
  };
}

// ------------------------------------------------------------------
// State — kept in module scope (resets on bot restart)
// ------------------------------------------------------------------
let config: ExampleConfig = {};
let logger!: PluginLogger; // assigned in onLoad before any events fire

// ------------------------------------------------------------------
// Plugin definition
// ------------------------------------------------------------------
const plugin: BotPlugin = {
  manifest: {
    id: 'example',
    name: 'Example Plugin',
    version: '1.0.0',
    description: 'Demonstrates commands, event handling, and config.',
    author: 'your-name',
  },

  // onLoad: parse config, do any async setup
  async onLoad(context: PluginContext) {
    config = parseConfig(context.config);
    logger = context.logger;
    context.logger.info(
      `Loaded. Watching channel: ${config.watchedChannelId ?? '(none configured)'}`,
    );
  },

  // onUnload: clean up if needed
  onUnload() {
    // nothing to clean up in this example
  },

  // commands: slash commands this plugin provides
  commands: [
    // /greet [user]
    {
      data: new SlashCommandBuilder()
        .setName('greet')
        .setDescription('Greet a user.')
        .addUserOption((opt) =>
          opt.setName('user').setDescription('The user to greet.').setRequired(false),
        ),
      async execute(interaction: ChatInputCommandInteraction) {
        const target = interaction.options.getUser('user') ?? interaction.user;
        await interaction.reply(`Hello, ${target.displayName}!`);
      },
    },

    // /roll [sides]
    {
      data: new SlashCommandBuilder()
        .setName('roll')
        .setDescription('Roll a dice.')
        .addIntegerOption((opt) =>
          opt
            .setName('sides')
            .setDescription('Number of sides (default: 6).')
            .setMinValue(2)
            .setMaxValue(1000)
            .setRequired(false),
        ),
      async execute(interaction: ChatInputCommandInteraction) {
        const sides = interaction.options.getInteger('sides') ?? 6;
        const result = Math.floor(Math.random() * sides) + 1;
        await interaction.reply(`🎲 Rolled **${result}** / ${sides}`);
      },
    },
  ],

  // events: Discord event handlers
  events: {
    messageCreate(message) {
      // Ignore bots and messages outside the watched channel
      if (message.author.bot) return;
      if (!config.watchedChannelId) return;
      if (message.channelId !== config.watchedChannelId) return;

      logger.info(`Message in watched channel: ${message.content}`);
    },
  },
};

export default plugin;
```

---

## Step 5 — Build and Deploy

Install dependencies and build the plugin from inside your plugin directory:

```bash
npm install
npm run build
```

This produces `dist/example.plugin.js`. Copy it into the bot's `plugins/` directory and restart the bot:

```bash
cp dist/example.plugin.js /path/to/bot/plugins/
node dist/index.js
```

The bot discovers `example.plugin.js` as a single-file plugin on startup and loads it.

> **During active development** inside the bot's own repository, skip the copy step — work directly in the `plugins/example/` directory. The bot loads the directory format automatically.

---

## Step 6 — Add the Plugin to `bot.config.json`

If you want the plugin to receive config (like `watchedChannelId`), add a section under `plugins.config`:

```json
{
  "discord": { "...": "..." },
  "plugins": {
    "exclude": [],
    "config": {
      "example": {
        "watchedChannelId": "1234567890123456789"
      }
    }
  }
}
```

If the plugin has no config, you can omit the section entirely — `context.config` will be `undefined`, and `parseConfig(undefined)` will return `{}`.

---

## Step 6 — Install Dependencies and Build

```bash
cd plugins/example
npm install
npm run build
```

This produces `plugins/example/dist/example.plugin.js`.

---

## Step 7 — Test in Directory Format

While developing, you don't need to copy anything. The bot shell loads directory-format plugins automatically:

```
plugins/
└── example/
    └── dist/
        └── example.plugin.js  ← bot loads this
```

Start the bot from the root:

```bash
npm run build   # build the bot shell
node dist/index.js
```

The bot should log:

```
[example] Loaded. Watching channel: (none configured)
```

And `/greet`, `/roll` should appear in your Discord server (if `guildIds` is set in config).

---

## Step 8 — Distribute as a Single File

Once the plugin is working, the distribution artifact is just the built file:

```
plugins/example/dist/example.plugin.js
```

Anyone who wants to use the plugin drops this file into their bot's `plugins/` directory:

```
plugins/
└── example.plugin.js   ← single-file format; bot auto-discovers it
```

No installation, no directory structure needed. The bot loads it identically.

---

## Tips and Common Patterns

### Validating and typing config

Always validate `context.config` in `onLoad()`. The type is `unknown` by design — it comes from JSON and can be anything. Use a parsing function that returns a safe typed object with defaults:

```typescript
function parseConfig(raw: unknown): MyConfig {
  if (typeof raw !== 'object' || raw === null) return { /* defaults */ };
  // ... validate each field
}
```

### Deferring long-running command responses

If your command does anything async (network request, file read), defer the reply immediately so Discord does not show an error:

```typescript
async execute(interaction) {
  await interaction.deferReply();          // tells Discord: "working on it"
  const result = await fetchSomething();
  await interaction.editReply(result);     // send the real response
}
```

### Keeping state between events

Store state in module-scope variables. State resets when the bot restarts — for persistence, write to a file or database.

```typescript
const activePollsByMessageId = new Map<string, PollData>();
```

### Handling reactions for a `/poll` command

```typescript
// In commands:
{
  data: new SlashCommandBuilder().setName('poll').setDescription('...'),
  async execute(interaction) {
    const msg = await interaction.reply({ content: '...', fetchReply: true });
    await msg.react('👍');
    await msg.react('👎');
    activePollsByMessageId.set(msg.id, { question: '...', votes: {} });
  },
},

// In events:
events: {
  messageReactionAdd(reaction, user) {
    if (user.bot) return;
    if (!activePollsByMessageId.has(reaction.message.id)) return;
    // record vote
  },
  messageReactionRemove(reaction, user) {
    if (user.bot) return;
    // remove vote
  },
},
```

### Logging

Use `context.logger` (captured in `onLoad`) for all output. It prefixes every line with `[plugin-id]` so log output from multiple plugins is easy to distinguish:

```
[example] Loaded.
[mcmanager] Connected to backend at https://...
[example] Message in watched channel: hello world
```

---

## Checklist Before Shipping

- [ ] `manifest.id` is unique (won't collide with other plugins the user might install)
- [ ] `onLoad()` validates `context.config` and provides sensible defaults for missing fields
- [ ] Every command handler calls `interaction.reply()` or `deferReply()` + `editReply()` — never leaves an interaction unanswered
- [ ] Event handlers filter out bot messages and irrelevant channels/guilds before doing any work
- [ ] `onUnload()` closes any open connections or timers
- [ ] `npm run build` produces `dist/[plugin-id].plugin.js` cleanly
- [ ] Plugin loads in directory format and in single-file format without errors
