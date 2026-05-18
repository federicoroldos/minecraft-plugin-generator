---
name: minecraft-plugin-generator
description: Generates complete, production-ready Minecraft Spigot/Paper/Bukkit plugins from a high-level description. Use this skill whenever the user wants to create or extend a Minecraft server plugin — custom commands, events, GUIs, economy hooks, custom items, cooldown systems, minigames, admin tools, data persistence, or any server-side mechanic. Trigger on phrases like "minecraft plugin", "spigot plugin", "paper plugin", "bukkit plugin", "custom command for my server", "I want my server to do X", or any description of a feature a player or admin would experience on a Minecraft server. Always use this skill even if the request seems simple — the skill ensures correct Spigot API patterns that Claude would otherwise miss.
---

# Minecraft Plugin Generator

Generates complete, compilable Minecraft plugins from a description. Output covers every file needed to build and deploy: Java source, plugin.yml, config.yml, pom.xml (or Gradle), and README.

**Before writing any Java code, read `references/spigot-patterns.md`.** It contains idiomatic patterns for the Spigot/Paper API that differ significantly from standard Java and will prevent common mistakes.

---

## Step 1 — Gather requirements

Extract these from the user's description. State your assumptions and proceed; only ask if something is genuinely ambiguous and would change the design significantly.

| Requirement | Default |
|---|---|
| MC target version | 1.20.4 |
| Platform | Paper (extends Spigot; preferred) |
| Build system | Maven |
| Data persistence | None unless clearly needed |
| Dependencies | None unless clearly needed |
| Java package | `com.<author>.<pluginname>` |

**Common optional dependencies** (only include when needed):
- `Vault` — economy, permissions abstraction
- `LuckPerms API` — fine-grained permission queries
- `PlaceholderAPI` — variable expansion in messages
- `WorldGuard` — region checks

---

## Step 2 — Plan before coding

Briefly state the architecture before generating. Cover:
- Plugin name, main class, Java package
- Every command: name, syntax, permission node, what it does
- Every event listened to and why
- Class breakdown: which classes exist and their responsibility
- Data model (if persistence is needed)

This plan is a few lines, not a spec doc. Present it and proceed unless the user objects.

---

## Step 3 — Generate all files

Produce the complete plugin. Use this directory layout exactly:

```
<PluginName>/
├── pom.xml                          ← Maven build (or build.gradle + settings.gradle)
├── README.md
└── src/
    └── main/
        ├── java/
        │   └── com/author/pluginname/
        │       ├── PluginName.java              ← Main class
        │       ├── commands/
        │       │   └── SomeCommand.java
        │       ├── listeners/
        │       │   └── SomeListener.java
        │       ├── managers/
        │       │   └── SomeManager.java         ← Business logic + state
        │       └── utils/
        │           └── MessageUtils.java        ← Chat/component helpers
        └── resources/
            ├── plugin.yml
            └── config.yml
```

Omit layers that aren't needed (e.g., no `managers/` if logic is trivial). Add layers that are needed (e.g., `data/`, `hooks/` for integration classes).

Read `references/common-templates.md` for boilerplate starting points. Adapt them — don't copy blindly.

---

## Step 4 — Build the jar automatically

After generating all files, **always build the plugin** so the user gets a ready-to-drop jar without asking. Do not skip this step or wait for the user to request it.

1. Run `mvn -v` once to confirm Maven is available. If it's missing, tell the user to install Maven (or a JDK 17+) and stop — don't try to work around it.
2. From the plugin directory, run `mvn -q clean package` (timeout ~180s; first build downloads dependencies and can take a minute).
3. If the build fails, read the Maven output, fix the source, and rebuild. Don't hand back a broken project.
4. Locate the produced jar in `target/<artifactId>-<version>.jar` and report its **absolute path** to the user in bold so it's easy to copy.

## Step 5 — Summarize and instruct

After the build succeeds, provide:
1. The absolute path of the built jar — this is the thing the user drops into `plugins/`
2. What each class does and why it exists (brief)
3. Install instructions: copy jar to `plugins/`, restart the server
4. Any known limitations or suggested next steps

---

## Code Quality Standards

**Architecture**
- Commands parse input and delegate to managers — no business logic in command classes
- Listeners react to events and delegate — no business logic in listener classes
- Managers own all state and business logic
- Utility classes are stateless

**Java style**
- Java 17+ features: records for data classes, sealed interfaces, switch expressions, text blocks for multi-line strings
- Prefer immutable data; use `final` fields
- Null-check all Bukkit lookups (`Bukkit.getPlayer()` returns null for offline players)
- Use Optional where appropriate instead of null returns

**Spigot/Paper specifics**
- Use Adventure `Component` API for all player-facing text (not legacy `§` codes or `ChatColor` — these are deprecated on Paper)
- Async rule: Bukkit API calls (world edits, entity spawns, inventory changes) **must** run on the main thread. File I/O, database queries, and HTTP calls **must** run async. Use `BukkitRunnable` or Paper's `CompletableFuture`-friendly scheduler for this boundary
- Register listeners via `Bukkit.getPluginManager().registerEvents(listener, this)` in `onEnable`
- Register commands in `plugin.yml` (not programmatically) and retrieve the executor in `onEnable`
- Never use deprecated Spigot methods — use the current API for the target version
- Config values (messages, cooldowns, amounts, material names) always go in config.yml, never hardcoded

**plugin.yml rules**
Always include:
- `name`, `version` (from Maven/Gradle property), `main`, `api-version`, `description`, `author`
- Every command block: `description`, `usage`, `permission`, `aliases` (if any)
- Every permission node: `description`, `default` (`op`, `true`, or `false`)

`api-version` must be the major MC version (e.g., `1.20` for 1.20.x). Omit patch version.

**Maven pom.xml rules**
- Use Spigot or Paper's Maven repository (not jcenter)
- Shade no Spigot/Paper/Bukkit classes — they're provided at runtime
- Shade any library not present on the server (e.g., sqlite-jdbc, HikariCP)
- Set `<java.version>17</java.version>` and configure both compiler and source/target encoding

---

## Reference files

- **`references/spigot-patterns.md`** — Read before writing Java. Covers: lifecycle, scheduler, Adventure API, GUI pattern, persistence (YAML flat files + SQLite), config API, common event patterns.
- **`references/common-templates.md`** — Boilerplate for main class, commands, listeners, plugin.yml, pom.xml. Use as starting point; always adapt to the actual plugin.
