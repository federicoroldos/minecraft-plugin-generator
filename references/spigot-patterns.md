# Spigot/Paper API Patterns Reference

Idiomatic patterns for plugin development. Read this before writing any Java code.

---

## Table of Contents
1. Plugin Lifecycle
2. Adventure Component API (messages)
3. Command Registration
4. Event System
5. Scheduler: Sync vs Async
6. Config API
7. Inventory GUI Pattern
8. Persistent Data Container (NBT tags)
9. YAML Flat-File Persistence
10. SQLite with HikariCP
11. Common Gotchas

---

## 1. Plugin Lifecycle

```java
public class MyPlugin extends JavaPlugin {

    private MyManager manager;

    @Override
    public void onEnable() {
        saveDefaultConfig(); // copies config.yml from jar if absent

        this.manager = new MyManager(this);

        // Register events
        getServer().getPluginManager().registerEvents(new MyListener(this, manager), this);

        // Register commands
        Objects.requireNonNull(getCommand("mycommand")).setExecutor(new MyCommand(this, manager));
        Objects.requireNonNull(getCommand("mycommand")).setTabCompleter(new MyCommand(this, manager));

        getLogger().info("MyPlugin enabled!");
    }

    @Override
    public void onDisable() {
        manager.saveAll(); // flush data before shutdown
        getLogger().info("MyPlugin disabled.");
    }

    public MyManager getManager() { return manager; }
}
```

---

## 2. Adventure Component API (Paper)

**Never use ChatColor or § codes on Paper.** Use the Adventure API:

```java
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import net.kyori.adventure.text.format.TextDecoration;
import net.kyori.adventure.text.minimessage.MiniMessage;

// Simple colored text
player.sendMessage(Component.text("Hello!", NamedTextColor.GREEN));

// Chained formatting
Component msg = Component.text("You earned ")
    .color(NamedTextColor.YELLOW)
    .append(Component.text("100 coins").color(NamedTextColor.GOLD).decorate(TextDecoration.BOLD))
    .append(Component.text("!").color(NamedTextColor.YELLOW));
player.sendMessage(msg);

// MiniMessage (best for config-driven messages)
MiniMessage mm = MiniMessage.miniMessage();
Component parsed = mm.deserialize("<green>Hello <bold><player></bold>!</green>"
    .replace("<player>", player.getName()));
player.sendMessage(parsed);

// Action bar
player.sendActionBar(Component.text("⚔ Cooldown: 3s").color(NamedTextColor.RED));

// Title
player.showTitle(Title.title(
    Component.text("Round Start!").color(NamedTextColor.GOLD),
    Component.text("Fight!").color(NamedTextColor.RED),
    Title.Times.times(Duration.ofMillis(500), Duration.ofSeconds(2), Duration.ofMillis(500))
));
```

**Practical: load messages from config and parse with MiniMessage:**
```java
public class MessageUtils {
    private static final MiniMessage MM = MiniMessage.miniMessage();

    public static Component parse(String miniMessageString) {
        return MM.deserialize(miniMessageString);
    }

    public static Component parse(String template, String... replacements) {
        // replacements: key, value, key, value...
        String s = template;
        for (int i = 0; i < replacements.length - 1; i += 2) {
            s = s.replace(replacements[i], replacements[i + 1]);
        }
        return MM.deserialize(s);
    }
}
```

config.yml:
```yaml
messages:
  welcome: "<green>Welcome to the server, <bold><player></bold>!</green>"
  no-permission: "<red>You don't have permission to do that.</red>"
```

---

## 3. Command Registration

### plugin.yml entry (required)
```yaml
commands:
  warp:
    description: Teleport to a named warp point.
    usage: /warp <name>
    permission: myplugin.warp
    aliases: [goto]
```

### CommandExecutor + TabCompleter (combined class)
```java
public class WarpCommand implements CommandExecutor, TabCompleter {

    private final WarpManager warpManager;

    public WarpCommand(MyPlugin plugin, WarpManager warpManager) {
        this.warpManager = warpManager;
    }

    @Override
    public boolean onCommand(CommandSender sender, Command command, String label, String[] args) {
        if (!(sender instanceof Player player)) {
            sender.sendMessage(Component.text("Only players can use this command.").color(NamedTextColor.RED));
            return true;
        }

        if (!player.hasPermission("myplugin.warp")) {
            player.sendMessage(Component.text("No permission.").color(NamedTextColor.RED));
            return true;
        }

        if (args.length != 1) {
            player.sendMessage(Component.text("Usage: /warp <name>").color(NamedTextColor.YELLOW));
            return true;
        }

        warpManager.teleportToWarp(player, args[0]);
        return true;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command command, String alias, String[] args) {
        if (args.length == 1) {
            return warpManager.getWarpNames().stream()
                .filter(name -> name.startsWith(args[0].toLowerCase()))
                .toList();
        }
        return List.of();
    }
}
```

---

## 4. Event System

### Registering a listener
```java
// In onEnable:
getServer().getPluginManager().registerEvents(new PlayerListener(this, manager), this);
```

### Listener class
```java
public class PlayerListener implements Listener {

    private final MyPlugin plugin;
    private final MyManager manager;

    public PlayerListener(MyPlugin plugin, MyManager manager) {
        this.plugin = plugin;
        this.manager = manager;
    }

    @EventHandler(priority = EventPriority.NORMAL, ignoreCancelled = true)
    public void onPlayerJoin(PlayerJoinEvent event) {
        Player player = event.getPlayer();
        manager.loadPlayerData(player.getUniqueId());
    }

    @EventHandler
    public void onPlayerQuit(PlayerQuitEvent event) {
        manager.savePlayerData(event.getPlayer().getUniqueId());
    }

    // Cancelling an event prevents its default behavior
    @EventHandler(priority = EventPriority.HIGH, ignoreCancelled = true)
    public void onPlayerDeath(PlayerDeathEvent event) {
        if (manager.isInArena(event.getEntity())) {
            event.setCancelled(true); // prevent normal death
        }
    }
}
```

**EventPriority order**: LOWEST → LOW → NORMAL → HIGH → HIGHEST → MONITOR
- Use MONITOR only to observe, never to modify
- Use ignoreCancelled = true to skip already-cancelled events

---

## 5. Scheduler: Sync vs Async

**Rule**: Bukkit API calls → main thread. File I/O, DB, HTTP → async.

### Delayed task (sync, one-shot)
```java
// Run after 20 ticks (1 second)
Bukkit.getScheduler().runTaskLater(plugin, () -> {
    player.sendMessage(Component.text("1 second later!"));
}, 20L);
```

### Repeating task (sync)
```java
BukkitTask task = Bukkit.getScheduler().runTaskTimer(plugin, () -> {
    // runs every 20 ticks (1 second) on main thread
    updateScoreboard();
}, 0L, 20L);

// To cancel later:
task.cancel();
```

### Async task
```java
Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
    // Safe: file I/O, DB query
    PlayerData data = database.loadPlayer(uuid);

    // Return to main thread for Bukkit API calls
    Bukkit.getScheduler().runTask(plugin, () -> {
        player.sendMessage(Component.text("Data loaded: " + data.coins()));
    });
});
```

### BukkitRunnable (cleaner self-referencing)
```java
new BukkitRunnable() {
    int ticks = 0;

    @Override
    public void run() {
        ticks++;
        player.sendActionBar(Component.text("Time: " + ticks + "s"));
        if (ticks >= 10) cancel();
    }
}.runTaskTimer(plugin, 0L, 20L);
```

---

## 6. Config API

```java
// onEnable: copies config.yml from jar if not present
saveDefaultConfig();

// Read values
String message = getConfig().getString("messages.welcome", "<green>Welcome!</green>");
int cooldown = getConfig().getInt("settings.cooldown-seconds", 30);
boolean enabled = getConfig().getBoolean("settings.enabled", true);
List<String> worlds = getConfig().getStringList("settings.allowed-worlds");

// Write and save
getConfig().set("player-data.some-uuid.coins", 100);
saveConfig();

// Reload from disk
reloadConfig();

// Custom config file (not config.yml)
File dataFile = new File(getDataFolder(), "data.yml");
if (!dataFile.exists()) saveResource("data.yml", false);
FileConfiguration data = YamlConfiguration.loadConfiguration(dataFile);
data.set("key", "value");
data.save(dataFile); // throws IOException — wrap in try/catch
```

---

## 7. Inventory GUI Pattern

Use `InventoryHolder` to distinguish plugin-owned inventories from normal ones.

```java
// GUI class
public class ShopGui implements InventoryHolder {

    private final Inventory inventory;

    public ShopGui(Player viewer) {
        this.inventory = Bukkit.createInventory(this, 27, Component.text("Shop").color(NamedTextColor.DARK_GREEN));
        populate(viewer);
    }

    private void populate(Player viewer) {
        ItemStack diamond = new ItemStack(Material.DIAMOND);
        ItemMeta meta = diamond.getItemMeta();
        meta.displayName(Component.text("Buy Diamond – 100 coins").color(NamedTextColor.AQUA));
        meta.lore(List.of(Component.text("Click to purchase").color(NamedTextColor.GRAY)));
        diamond.setItemMeta(meta);
        inventory.setItem(13, diamond);

        // Fill empty slots with gray glass panes
        ItemStack filler = new ItemStack(Material.GRAY_STAINED_GLASS_PANE);
        ItemMeta fillerMeta = filler.getItemMeta();
        fillerMeta.displayName(Component.empty());
        filler.setItemMeta(fillerMeta);
        for (int i = 0; i < inventory.getSize(); i++) {
            if (inventory.getItem(i) == null) inventory.setItem(i, filler);
        }
    }

    @Override
    public Inventory getInventory() { return inventory; }

    public void open(Player player) { player.openInventory(inventory); }
}

// Listener for click handling
@EventHandler
public void onInventoryClick(InventoryClickEvent event) {
    if (!(event.getInventory().getHolder() instanceof ShopGui gui)) return;
    event.setCancelled(true); // prevent item movement

    if (!(event.getWhoClicked() instanceof Player player)) return;
    if (event.getCurrentItem() == null) return;

    if (event.getSlot() == 13) {
        shopManager.purchase(player, "diamond");
    }
}

// Listener to prevent item drag-out
@EventHandler
public void onInventoryDrag(InventoryDragEvent event) {
    if (event.getInventory().getHolder() instanceof ShopGui) {
        event.setCancelled(true);
    }
}
```

---

## 8. Persistent Data Container (NBT tags)

Store custom data on ItemStacks, Entities, or Chunks without external storage.

```java
// Define key (store in your plugin class or a constants class)
NamespacedKey CUSTOM_SWORD_KEY = new NamespacedKey(plugin, "custom_sword");

// Write to an item
ItemStack sword = new ItemStack(Material.DIAMOND_SWORD);
ItemMeta meta = sword.getItemMeta();
meta.getPersistentDataContainer().set(CUSTOM_SWORD_KEY, PersistentDataType.BOOLEAN, true);
sword.setItemMeta(meta);

// Read from an item
boolean isCustom = sword.getItemMeta()
    .getPersistentDataContainer()
    .getOrDefault(CUSTOM_SWORD_KEY, PersistentDataType.BOOLEAN, false);

// Works on entities too
entity.getPersistentDataContainer().set(key, PersistentDataType.STRING, "arena-zombie");
```

---

## 9. YAML Flat-File Persistence

Good for small-scale data (< a few thousand records).

```java
public class YamlDataStore {

    private final File file;
    private FileConfiguration data;

    public YamlDataStore(JavaPlugin plugin, String fileName) {
        this.file = new File(plugin.getDataFolder(), fileName);
        plugin.getDataFolder().mkdirs();
        reload();
    }

    public void reload() {
        data = YamlConfiguration.loadConfiguration(file);
    }

    public void saveCoins(UUID uuid, int coins) {
        data.set(uuid.toString() + ".coins", coins);
        saveAsync();
    }

    public int loadCoins(UUID uuid) {
        return data.getInt(uuid.toString() + ".coins", 0);
    }

    private void saveAsync() {
        // YAML save blocks — always do it async
        Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
            try { data.save(file); }
            catch (IOException e) { plugin.getLogger().severe("Failed to save data: " + e.getMessage()); }
        });
    }
}
```

---

## 10. SQLite with HikariCP

For larger datasets. Shade `sqlite-jdbc` and `HikariCP` in pom.xml.

```java
public class Database {

    private final HikariDataSource dataSource;

    public Database(JavaPlugin plugin) {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl("jdbc:sqlite:" + plugin.getDataFolder() + "/data.db");
        config.setMaximumPoolSize(5);
        config.setConnectionTimeout(30000);
        this.dataSource = new HikariDataSource(config);
        createTables();
    }

    private void createTables() {
        try (Connection conn = dataSource.getConnection();
             Statement stmt = conn.createStatement()) {
            stmt.execute("""
                CREATE TABLE IF NOT EXISTS player_data (
                    uuid TEXT PRIMARY KEY,
                    coins INTEGER NOT NULL DEFAULT 0,
                    last_seen INTEGER NOT NULL
                )
            """);
        } catch (SQLException e) {
            throw new RuntimeException("Failed to create tables", e);
        }
    }

    public CompletableFuture<Integer> getCoins(UUID uuid) {
        return CompletableFuture.supplyAsync(() -> {
            try (Connection conn = dataSource.getConnection();
                 PreparedStatement ps = conn.prepareStatement("SELECT coins FROM player_data WHERE uuid = ?")) {
                ps.setString(1, uuid.toString());
                ResultSet rs = ps.executeQuery();
                return rs.next() ? rs.getInt("coins") : 0;
            } catch (SQLException e) {
                throw new RuntimeException(e);
            }
        });
    }

    public void close() { dataSource.close(); }
}
```

Usage (call async, then back to main thread):
```java
database.getCoins(player.getUniqueId()).thenAcceptAsync(coins -> {
    Bukkit.getScheduler().runTask(plugin, () ->
        player.sendMessage(Component.text("Coins: " + coins).color(NamedTextColor.GOLD))
    );
});
```

---

## 11. Common Gotchas

| Mistake | Correct approach |
|---|---|
| Using `§` color codes or `ChatColor` | Use Adventure `Component` API |
| Calling Bukkit API from async thread | Schedule back to main thread with `runTask()` |
| Saving config/files on main thread | Always save async |
| `Bukkit.getPlayer(name)` for offline data | Use `UUID` and `Bukkit.getOfflinePlayer(uuid)` |
| Hardcoding messages | Put all strings in config.yml |
| `getCommand()` without null check | Use `Objects.requireNonNull(getCommand("name"))` |
| Registering commands in `onEnable` code | Register in `plugin.yml`; only set executor in `onEnable` |
| `ItemMeta` without null check | `getItemMeta()` can return null for AIR — check material first |
| Forgetting to cancel tasks in `onDisable` | Keep a list of `BukkitTask` and cancel in `onDisable` |
| Loading player data on `PlayerJoinEvent` sync | Load async on join, cache in memory |
| Using deprecated `sendMessage(String)` on Paper | Use `sendMessage(Component)` |
