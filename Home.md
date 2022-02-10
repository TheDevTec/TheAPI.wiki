| Class | Description |
| --- | --- |
| [EconomyAPI](http://milkbowl.github.io/VaultAPI/) | ``Same methods as in the VaultAPI (Not require implementing Vault & hooking Vault Economy manually)`` |
| [EnchantmentAPI](https://github.com/TheDevTec/TheAPI/wiki/EnchantmentAPI) | `Convertor of mojang enchant names to bukkit enchants` |
| NameTagAPI | `Editor of nametag above player (Prefix, suffix, color and sorting in tab via teamName` |
| MemoryAPI | `Utility to get real time usage of memory` |
| ResourcePackAPI | `Set to player resource pack manually with responde (callable)` **1.8+** ONLY |
| SignAPI | `Manage actions on right click on sign` |
| TabListAPI | `Change player's tablist header, footer and tablist name via packets` |
| BlocksAPI | `Manage blocks in the world in the async threads for best performance` |
| VirtualSchematic | `Our own schematic system without saving to the file` |
| WorldSchematic | `Our own schematic system with saving to the file` |
| BossBar | `BossBar support` **1.7.10 - 1.8.9** ONLY |
| Config | `Our own Configuration API using Data class` |
| Data | `Our own Configuration API (raw)` |
| User | `Per-player user file data` |
| CooldownAPI | `Per-player cooldowns` |
| GUI |`Chest GUI creator with item actions` |
| AnvilGUI | `Anvil GUI creator with item actions` |
| ItemGUI | `ItemGUI interaction item` |
| ParticleAPI | `Send particles via packets to spec. players` |
| Particle | `Particle builder class` |
| ParticleData | `Particle data (color, note, itemstack) class` |
| PlaceholderAPI | `PlaceholderAPI intergration hook (if available)` |
| PlaceholderRegister | `Placeholder extension class - PlaceholderAPI` |
| ThePlaceholderAPI | `Our own placeholders without limits` |
| ThePlaceholder | `Placeholder extension class - ThePlaceholderAPI` |
| PunishmentAPI | `Punishment api intergration - require implementing from another plugin (For example from our plugin SCR)` |
| Punishment | `Punishment informations holder` |
| ScoreboardAPI | `Unlimited scoreboard api (1.7.10 - 1.12.2 is limited to 48 chars)` |
| SimpleScore | `Easier manipulation with ScoreboardAPI - Simple methods` |
| Scheduler | `Similiar to BukkitScheduler, but with less caching in memory` |
| Tasker | `Similiar to BukkitRunnable` |
| SocketClient | `Socket connection holder` |
| Server | `Socket connection server` |
| RankingAPI<K,V> | `Sort map by values` |
| SortedMap | `Sort map by keys/values and return ComparableObject<K,V>[] or Map<K,V>` |
| SQLAPI | `Simple sql api` |
| ComponentAPI | `Converting String to BaseComponent, IChatBaseComponent or our own Component` |
| Json | `Simple json manipulation class - Converting Object to String or vice versa` |
| Maker | `Simplier way to work with Json` |
| Listener | `Our own async listeners holder - very similiar to bukkit one` |
| EventHandler | `Event handler of listener` |
| Event | `Event class of listener` |
| NmsProvider | `NMS provider` |
| PacketListener | `Our own packet listener - Similiar to ProtocolLib` |
| Ref | `Reflections helper class` |
| Animation | `Animations helper class (creator)` |
| Compressors | `Compress or decompress byte[]` |
| PercentageList<T> | `Percentage list - get random value from "list" via percent` |
| Position | `Position class - Get async block at spec. position or set block to another type` |
| SpigotUpdateChecker | `Simple spigot update checker` |
| StreamUtils | `Convert InputStream or File (FileInputStream) to the String` |
| StringUtils | `Huge util of useful methods like colorizing string with gradient support` |
| TheMaterial | `Convert Material to IBlockData, Block or NMS ItemStack` |
| VersionChecker | `Compare two versions and return result if compared version is newer, older or same` |
| WorldsAPI | `Manager of worlds - create, delete or import worlds` |
| TheAPI | `Main api class of plugin` |