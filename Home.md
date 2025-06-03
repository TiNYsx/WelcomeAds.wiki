# WelcomeAds Wiki

Welcome to the **WelcomeAds** plugin wiki! Here you'll find detailed guides, configuration examples, and helpful tips for getting the most out of the plugin.

### Getting Started:
- [Installation Guide](#installation-guide)
- [Configuration Guide](#configuration-guide)
- [Customizing Pages](#customizing-pages)
- [Examples](#examples)

### Usefull links
- [Material List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
- [Sound List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html)
- [Enchantment List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
- [Flag List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)
- [RGB Color picker](https://www.w3schools.com/colors/colors_rgb.asp)
- [Minecraft Text/Color generator](https://www.birdflop.com/resources/rgb/)

---

## Installation Guide

Follow these steps to install WelcomeAds on your Minecraft server:

1. Download the latest `.jar` file from the [GitHub Releases](https://github.com/yourrepo/releases) or SpigotMC page.
2. Place the `.jar` file in your server's `plugins` folder.
3. Restart or reload your server.
4. Check the `config.yml` file generated in the `plugins/WelcomeAds` folder and modify it as needed.

### Requirements:
- Minecraft server version: **1.20.x**
- Optional: One of the following plugins for easier configuration:
  - [ItemsAdder](https://spigotmc.org/itemsadder)
  - [Oraxen](https://spigotmc.org/oraxen)
  - [NexO](https://mcmodels.net/products/13172/nexo)

If you're not using the above plugins, you'll need to create custom font textures for GUI backgrounds and images. Refer to the [Customizing Pages](#customizing-pages) guide for more details.

---

## Configuration Guide

The `config.yml` file contains all the settings for customizing your WelcomeAds plugin. Below is an explanation of each section.

### **General Settings**
```yaml
joinpage: "welcome1"  # The first page to show when a player joins.
loadtype: "both"      # Choose to load on join, after resource pack load, or both.
persession: true      # Set this to show welcomeads once per server session, reset after the server restart.
permission: "welcomeads.reload"  # Permission to reload the plugin.
background: 
  enable: true
  text: "&0%img_vanilla_walcome_shift_l_1536%&0%img_vanilla_walcome_background%&0%img_vanilla_walcome_shift_l_1014%"
  stay: 0
  fadeout: 10
```
- `joinpage`: The default page to open when a player joins.
- `loadtype`: The event trigger to show the join page (`onstart`, `onresourcepack`, or `both`).
- `persession`: The setting to show the welcomeads screen once per server session or not. (`true`, `false`)
- `permission`: The permission required for `/welcomeads reload`.
- `background`: Controls the title background:
  - `enable`: Whether to display a background image.
  - `text`: Custom emojis or font textures for the background.
  - `stay` and `fadeout`: Timing for how long the background is displayed and its fade-out duration.

### **Inventory Pages**
Each page is configured under the `inventory` section.

Example:
```yaml
inventory:
  'welcome1':                                             # Inventory/ GUI name
    enable: true                                          # Turn on/ off for this inventory
    force: true                                           # Force player to stay, cancelling inventory close event
    permission: "welcomeads.open.welcome1"                # Permission to access this page
    title: "%img_vanilla_walcome_screen%"                 # Set the title of the inventory, you can use both text and placeholder
    nextpage: 'welcome2'                                  # Next page inventory name
    delay: 100                                            # Delay before page change
    background:                                           # Background override for this page
      enable: true
      text: "&0%img_vanilla_walcome_shift_l_1536%&x&c&d&e&6&c&3%img_vanilla_walcome_background%&0%img_vanilla_walcome_shift_l_1014%"
      stay: 0
      fadeout: 10
    events:                                               # Event section
      'onInventoryClose':
        commands:
        - "[console]help <player>"
    items:
      '1':                                                # Item name (can use any)
        material: "PLAYER_HEAD"                           # Item material
        slot: 49                                          # Slot index (54 slot inventory)
        name: "&aPlayer Profile"                          # In-Game Item name
        modeldata: 10000                                  # Item custom model data
        lore:                                             # Lore (can add more than 1 line)
        - "&r"
        - "&7Name: &a%player_name%"
        - "&fThanks for being part of our Community!"
        commands:                                         # Command that will run when player clicks the item
        - "[console]welcomeads open welcome2 <player>"
        enchantments:                                     # Item enchantment
        - "SHARPNESS:5"
        flags:                                            # Hide flags
        - "HIDE_ENCHANTMENTS"
        dyes:                                             # Dye color for Leather items and Potion
        - "00:255:128"
```

### Explanation of Key Sections:
- `enable`: Whether this page is active.
- `force`: To force the player to can't close the current page.
- `permission`: Permission to access this inventory page.
- `title`: Title of the inventory GUI.
- `nextpage`: The next page to open automatically after a delay.
- `delay`: Time in ticks before moving to the next page.
- `background`: Custom background settings per page.
- `items`: Define the items displayed in this inventory.
- `events`: Custom actions triggered by events (e.g., `onInventoryClose`).

### **Item Commands**
```yaml
commands:
  - "[console]command"     # Run command as console
  - "[player]command"      # Run command as the player
  - "[close]"              # Close the GUI
  - "[sound]minecraft:sound.name"    # Play a sound to the player (only use lower case sound name with 'minecraft:' prefix)
```

---

## Customizing Pages

### Adding New Pages
1. Open the `config.yml` file in the `plugins/WelcomeAds` folder.
2. Add a new page under the `inventory` section:
   ```yaml
   'welcome4':
     enable: true
     permission: "welcomeads.open.welcome4"
     title: "%img_custom_page%"
     nextpage: 'welcome1'
     delay: 100
     items:
       '1':
         material: "DIAMOND_BLOCK"
         slot: 49
         name: "&fSpecial Thanks!"
         lore:
         - "&r"
         - "&fWe appreciate your support!"
         - "&r"
         commands:
         - "[close]"
   ```

3. Save the file and reload the plugin using `/welcomeads reload`.

### Integration with ItemsAdder, Oraxen, or NexO
If you’re using **ItemsAdder**, example configuration files are provided with the plugin. To convert these for **Oraxen** or **NexO**, follow these steps:
1. Open the ItemsAdder example configuration.
2. Adapt the format to your preferred plugin.
3. Ensure the font textures match the placeholders used in `config.yml`.

### Without Third-Party Plugins
If you don’t use ItemsAdder, Oraxen, or NexO, you’ll need to manually create font textures for custom backgrounds and GUI images. Refer to [Minecraft Resource Pack Documentation](https://minecraft.fandom.com/wiki/Resource_pack) for guidance.

---

## Examples

### Example: Simple Welcome Page
```yaml
inventory:
  'welcome_simple':
    enable: true
    title: "Welcome!"
    items:
      '1':
        material: "EMERALD_BLOCK"
        slot: 22
        name: "&aClick me to start!"
        commands:
        - "[console]say Welcome to the server!"
```

### Example: Multi-Page Welcome Screen
```yaml
inventory:
  'welcome1':
    enable: true
    title: "Welcome Page 1"
    nextpage: "welcome2"
    items:
      '1':
        material: "BOOK"
        slot: 13
        name: "&fRules"
        commands:
        - "[console]say Follow the rules!"
  'welcome2':
    enable: true
    title: "Welcome Page 2"
    items:
      '1':
        material: "DIAMOND"
        slot: 15
        name: "&fEnjoy the Server!"
        commands:
        - "[console]say Have fun!"
```

Use these examples as templates to build your own custom welcome pages!
