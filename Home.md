# WelcomeAds Wiki

Welcome to the **WelcomeAds** plugin wiki! Here you'll find detailed guides, configuration examples, and helpful tips for getting the most out of the plugin.

### Getting Started:
- [Installation Guide](#installation-guide)
- [Configuration Guide](#configuration-guide)
- [Customizing Pages](#customizing-pages)
- [Examples](#examples)

---

## Installation Guide

Follow these steps to install WelcomeAds on your Minecraft server:

1. Download the latest `.jar` file from the [GitHub Releases](https://github.com/yourrepo/releases) or SpigotMC page.
2. Place the `.jar` file in your server's `plugins` folder.
3. Restart or reload your server.
4. Check the `config.yml` file generated in the `plugins/WelcomeAds` folder and modify it as needed.

### Requirements:
- Minecraft server version: **1.20.x**
- [PlayerHeads](https://github.com/crashdemons/PlayerHeads/releases) plugin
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
joinpage: "welcome1" # The first page to show when a player joins.
background: 
  enable: true
  text: "&0%img_welcomeads_shift_l_1536%&0%img_welcomeads_background%&0%img_welcomeads_shift_l_1014%"
  stay: 0
  fadeout: 10
```
- `joinpage`: The default page to open when a player joins.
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
    title: "%img_welcomeads_page_1%"                      # Set the title of the inventory, you can use both text and placeholder
    open-sound: "minecraft:ui.loom.select_pattern"        # Inventory open sound
    nextpage: 'welcome2'                                  # Next page inventory name
    delay: 100                                            # Delay before page change
    items:
      '1':                                                # Item name (can use any)
        material: "PLAYER_HEAD"                           # Item material
        slot: 49                                          # Slot index (54 slot inventory)
        name: "&aPlayer Profile"                          # In-Game Item name
        lore:                                             # Lore (can add more than 1 line)
        - "&r"
        - "&7Name: &a%player_name%"
        - "&fThanks for being part of our Community!"
        commands:                                         # Command that will run when player click on the item
        - "[console]welcomeads open welcome2 <player>"
```
- `enable`: Whether this page is active.
- `title`: Title of the inventory GUI.
- `open-sound`: Sound played when the inventory opens.
- `nextpage`: The next page to open automatically after a delay.
- `items`: Define the items displayed in this inventory.

- `PLAYER_HEAD` item type : You can use `:` (colon) to define the player name that you want to display, and that player must online.
   ```yaml
    items:
      '1':
        material: "PLAYER_HEAD:LaDieS_Elisa"   
   ```

For more examples, see the [Examples](#examples) page.

---

## Customizing Pages

### Pre-Build command
1. You can use `[command]<command>` to use the command as OP and use `[player]<command>` to run command as player when the player click the item.
   
   ```yaml
         commands:
         - "[console]welcomeads open welcome2 <player>"
         - "[player]spawn"
   ```
2. You can use `[close]` to close the gui when player click the item.
3. You can use `[sound]<sound>` to directly play sound to player.

   ```yaml
         commands:
         - "[sound]minecraft:ui.loom.select_pattern"
   ```

### Adding New Pages
1. Open the `config.yml` file in the `plugins/WelcomeAds` folder.
2. Add a new page under the `inventory` section:
   ```yaml
   'welcome4':
     enable: true
     title: "%img_custom_page%"
     open-sound: "minecraft:block.note_block.pling"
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
