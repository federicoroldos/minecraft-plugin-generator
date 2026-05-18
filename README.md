# minecraft-plugins-generator

A [Claude Code](https://claude.com/claude-code) skill that generates complete, production-ready Minecraft Spigot/Paper/Bukkit plugins from a high-level description.

Describe what you want your server to do — custom commands, events, GUIs, economy hooks, minigames, admin tools — and Claude produces every file needed to build and deploy: Java source, `plugin.yml`, `config.yml`, `pom.xml`, and a README.

## Install

Clone this repo into your Claude Code skills directory, using the skill name as the folder name:

```bash
git clone https://github.com/<your-username>/minecraft-plugins-generator.git ~/.claude/skills/minecraft-plugin-generator
```

On Windows (PowerShell):

```powershell
git clone https://github.com/<your-username>/minecraft-plugins-generator.git "$env:USERPROFILE\.claude\skills\minecraft-plugin-generator"
```

The folder must be named `minecraft-plugin-generator` so Claude Code can match it to the skill defined in `SKILL.md`.

## Usage

Once installed, just ask Claude Code for a plugin in any project:

> Make me a plugin that gives players a cooldown on the `/fly` command.

> I want a custom GUI shop that uses Vault for economy.

Claude will invoke the skill automatically.

## Contents

- `SKILL.md` — skill definition and step-by-step generation workflow
- `references/spigot-patterns.md` — idiomatic Spigot/Paper API patterns
- `references/common-templates.md` — reusable plugin scaffolding

## License

MIT
