# Common Templates

Boilerplate for plugin structures. Always adapt these — don't copy blindly.

---

## Table of Contents
1. Main Plugin Class
2. plugin.yml
3. config.yml (typical)
4. Maven pom.xml (Paper 1.20.4)
5. Gradle (Paper 1.20.4)
6. CommandExecutor + TabCompleter
7. Event Listener
8. Manager Class
9. SQLite pom.xml additions

---

## 1. Main Plugin Class

```java
package com.author.pluginname;

import com.author.pluginname.commands.SomeCommand;
import com.author.pluginname.listeners.SomeListener;
import com.author.pluginname.managers.SomeManager;
import org.bukkit.plugin.java.JavaPlugin;
import java.util.Objects;

public final class PluginName extends JavaPlugin {

    private SomeManager someManager;

    @Override
    public void onEnable() {
        saveDefaultConfig();

        this.someManager = new SomeManager(this);

        getServer().getPluginManager().registerEvents(new SomeListener(this, someManager), this);

        var cmd = Objects.requireNonNull(getCommand("somecommand"));
        var executor = new SomeCommand(this, someManager);
        cmd.setExecutor(executor);
        cmd.setTabCompleter(executor);

        getLogger().info("PluginName v" + getDescription().getVersion() + " enabled.");
    }

    @Override
    public void onDisable() {
        if (someManager != null) someManager.shutdown();
        getLogger().info("PluginName disabled.");
    }

    public SomeManager getSomeManager() { return someManager; }
}
```

---

## 2. plugin.yml

```yaml
name: PluginName
version: '${project.version}'
main: com.author.pluginname.PluginName
api-version: '1.20'
description: Short description of what this plugin does.
author: YourName
website: https://example.com

commands:
  somecommand:
    description: Does something useful.
    usage: /somecommand <arg>
    permission: pluginname.somecommand
    aliases: [sc, some]

  admincommand:
    description: Admin-only control command.
    usage: /admincommand reload|info
    permission: pluginname.admin

permissions:
  pluginname.somecommand:
    description: Allows using /somecommand.
    default: true

  pluginname.admin:
    description: Allows admin commands.
    default: op

  pluginname.*:
    description: All PluginName permissions.
    default: op
    children:
      pluginname.somecommand: true
      pluginname.admin: true
```

---

## 3. config.yml (typical)

```yaml
# PluginName Configuration

settings:
  enabled: true
  cooldown-seconds: 30
  max-uses-per-day: 5
  allowed-worlds:
    - world
    - world_nether

messages:
  # MiniMessage format: https://docs.advntr.dev/minimessage/format.html
  no-permission: "<red>You don't have permission to do that.</red>"
  on-cooldown: "<yellow>Please wait <bold><seconds></bold>s before using this again.</yellow>"
  success: "<green>Done!</green>"
  player-only: "<red>This command can only be used by players.</red>"
  invalid-args: "<red>Usage: <usage></red>"
```

---

## 4. Maven pom.xml (Paper 1.20.4)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.author</groupId>
    <artifactId>pluginname</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>17</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <repositories>
        <repository>
            <id>papermc</id>
            <url>https://repo.papermc.io/repository/maven-public/</url>
        </repository>
    </repositories>

    <dependencies>
        <!-- Paper API — provided at runtime, do NOT shade -->
        <dependency>
            <groupId>io.papermc.paper</groupId>
            <artifactId>paper-api</artifactId>
            <version>1.20.4-R0.1-SNAPSHOT</version>
            <scope>provided</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>${java.version}</source>
                    <target>${java.version}</target>
                    <encoding>UTF-8</encoding>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>3.5.1</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals><goal>shade</goal></goals>
                        <configuration>
                            <createDependencyReducedPom>false</createDependencyReducedPom>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
            </resource>
        </resources>
    </build>
</project>
```

---

## 5. Gradle (Paper 1.20.4)

`settings.gradle.kts`:
```kotlin
rootProject.name = "PluginName"
```

`build.gradle.kts`:
```kotlin
plugins {
    java
    id("com.github.johnrengelman.shadow") version "8.1.1"
}

group = "com.author"
version = "1.0.0"

java {
    toolchain.languageVersion.set(JavaLanguageVersion.of(17))
}

repositories {
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    compileOnly("io.papermc.paper:paper-api:1.20.4-R0.1-SNAPSHOT")
}

tasks {
    shadowJar {
        archiveClassifier.set("")
    }
    build {
        dependsOn(shadowJar)
    }
    processResources {
        filesMatching("plugin.yml") {
            expand("version" to version)
        }
    }
}
```

---

## 6. CommandExecutor + TabCompleter

```java
package com.author.pluginname.commands;

import com.author.pluginname.PluginName;
import com.author.pluginname.managers.SomeManager;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.command.TabCompleter;
import org.bukkit.entity.Player;
import java.util.List;

public class SomeCommand implements CommandExecutor, TabCompleter {

    private final PluginName plugin;
    private final SomeManager manager;

    public SomeCommand(PluginName plugin, SomeManager manager) {
        this.plugin = plugin;
        this.manager = manager;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (!(sender instanceof Player player)) {
            sender.sendMessage(Component.text("Only players can use this command.").color(NamedTextColor.RED));
            return true;
        }

        if (!player.hasPermission("pluginname.somecommand")) {
            player.sendMessage(Component.text(
                plugin.getConfig().getString("messages.no-permission", "<red>No permission.</red>"))
                // ideally use MiniMessage: MessageUtils.parse(...)
            );
            return true;
        }

        if (args.length == 0) {
            // show usage
            player.sendMessage(Component.text("Usage: /somecommand <arg>").color(NamedTextColor.YELLOW));
            return true;
        }

        switch (args[0].toLowerCase()) {
            case "reload" -> {
                plugin.reloadConfig();
                player.sendMessage(Component.text("Config reloaded.").color(NamedTextColor.GREEN));
            }
            case "info" -> manager.sendInfo(player);
            default -> player.sendMessage(Component.text("Unknown subcommand.").color(NamedTextColor.RED));
        }

        return true;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] args) {
        if (args.length == 1) {
            return List.of("reload", "info").stream()
                .filter(s -> s.startsWith(args[0].toLowerCase()))
                .toList();
        }
        return List.of();
    }
}
```

---

## 7. Event Listener

```java
package com.author.pluginname.listeners;

import com.author.pluginname.PluginName;
import com.author.pluginname.managers.SomeManager;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerJoinEvent;
import org.bukkit.event.player.PlayerQuitEvent;

public class SomeListener implements Listener {

    private final PluginName plugin;
    private final SomeManager manager;

    public SomeListener(PluginName plugin, SomeManager manager) {
        this.plugin = plugin;
        this.manager = manager;
    }

    @EventHandler(priority = EventPriority.NORMAL)
    public void onPlayerJoin(PlayerJoinEvent event) {
        manager.onPlayerJoin(event.getPlayer());
    }

    @EventHandler
    public void onPlayerQuit(PlayerQuitEvent event) {
        manager.onPlayerQuit(event.getPlayer());
    }
}
```

---

## 8. Manager Class

```java
package com.author.pluginname.managers;

import com.author.pluginname.PluginName;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.entity.Player;
import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

public class SomeManager {

    private final PluginName plugin;
    // In-memory cache keyed by UUID — load on join, save on quit
    private final Map<UUID, PlayerData> cache = new HashMap<>();

    public SomeManager(PluginName plugin) {
        this.plugin = plugin;
    }

    public void onPlayerJoin(Player player) {
        // Load data (sync here for simplicity; use async + DB for real persistence)
        cache.put(player.getUniqueId(), loadData(player.getUniqueId()));
    }

    public void onPlayerQuit(Player player) {
        PlayerData data = cache.remove(player.getUniqueId());
        if (data != null) saveData(player.getUniqueId(), data);
    }

    public void sendInfo(Player player) {
        PlayerData data = cache.getOrDefault(player.getUniqueId(), new PlayerData(0));
        player.sendMessage(Component.text("Your data: " + data).color(NamedTextColor.AQUA));
    }

    private PlayerData loadData(UUID uuid) {
        // Read from flat file or DB
        int value = plugin.getConfig().getInt("data." + uuid + ".value", 0);
        return new PlayerData(value);
    }

    private void saveData(UUID uuid, PlayerData data) {
        plugin.getConfig().set("data." + uuid + ".value", data.value());
        plugin.saveConfig();
    }

    public void shutdown() {
        // Called from onDisable — save everything in cache
        cache.forEach(this::saveData);
        cache.clear();
    }

    // Simple record for player state
    public record PlayerData(int value) {}
}
```

---

## 9. SQLite / HikariCP pom.xml additions

Add inside `<dependencies>`:
```xml
<!-- SQLite JDBC — shade this -->
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.45.1.0</version>
    <scope>compile</scope>
</dependency>

<!-- HikariCP connection pool — shade this -->
<dependency>
    <groupId>com.zaxxer</groupId>
    <artifactId>HikariCP</artifactId>
    <version>5.1.0</version>
    <scope>compile</scope>
</dependency>
```

Add inside the `<shade>` plugin configuration:
```xml
<relocations>
    <!-- Relocate shaded libs to avoid classpath conflicts -->
    <relocation>
        <pattern>org.sqlite</pattern>
        <shadedPattern>com.author.pluginname.libs.sqlite</shadedPattern>
    </relocation>
    <relocation>
        <pattern>com.zaxxer.hikari</pattern>
        <shadedPattern>com.author.pluginname.libs.hikari</shadedPattern>
    </relocation>
</relocations>
```
