# WelcomeAds Wiki

Welcome to the **WelcomeAds** plugin wiki! Here you'll find detailed guides, configuration examples, and helpful tips for getting the most out of the plugin.

### Getting Started:
- [Installation Guide](#installation-guide)
- [Configuration Guide](#configuration-guide)
- [Placeholders](#placeholders)
- [Examples](#examples)

### Useful links
- [Material List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)
- [Enchantment List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html)
- [Flag List](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/inventory/ItemFlag.html)
- [RGB Color picker](https://www.w3schools.com/colors/colors_rgb.asp)
- [Minecraft Text/Color generator](https://www.birdflop.com/resources/rgb/)

---

## Installation Guide

Follow these steps to install WelcomeAds on your Minecraft server:

1.  Download the latest `.jar` file from the plugin's official SpigotMC or Modrinth page.
2.  Place the `.jar` file in your server's `plugins` folder.
3.  Restart or reload your server.
4.  The plugin will generate a `WelcomeAds` folder containing `config.yml`, `container.yml`, `inventory.yml`, and `lang.yml`. Modify these as needed.

### Requirements:
- Minecraft server version: **1.20.x** (or as specified on the plugin page)
- **PlaceholderAPI** is recommended for full placeholder support.
- Optional (for custom images in GUIs):
    - [ItemsAdder](https://spigotmc.org/resources/itemsadder.73355/)
    - [Oraxen](https://www.spigotmc.org/resources/oraxen.72442/)

If you are not using a plugin like ItemsAdder or Oraxen, you will need to create your own resource pack with custom font textures to use image-based placeholders like `%img_...%`.

---

## Configuration Guide

WelcomeAds now uses a multi-file configuration system to make management easier and more organized.

1.  **`config.yml`**: Handles global settings.
2.  **`container.yml`**: Defines sequences of inventories (pages).
3.  **`inventory.yml`**: Designs the content and items of each individual page.
4.  **`lang.yml`**: Manages all plugin messages.

### 1. `config.yml` - Main Configuration

This file controls the core behavior of the plugin.

```yaml
# setting the `on join` page, you can select one of your containers from the list below
joinpage: "welcome-1"

# loading type, you can use 
# "onjoin" to load the `join page` after player join the server
# "onresourcepack" to load the `join page` after player loaded the server's resourcepack
# "both" for both event.
loadtype: "onjoin"

# setting this to `true` will show the welcomeads to the player only once per server session.
persession: true

# the permission to give access to `welcomeads reload` command, normally give this to admin/owner role.
permission: "welcomeads.reload"

# this is the default background that will be used for all inventories if the background is not set.
# you can use the image from resourcepack, or use the hex color code.
global-background: 
  text: "&0%img_welcomeads_shift_l_1536%&e%img_welcomeads_background%&0%img_welcomeads_shift_l_1014%"
  fadein: 0
  stay: 0
  fadeout: 10
```

* `joinpage`: The ID of the container (from `container.yml`) to show when a player joins.
* `loadtype`: When to show the `joinpage`.
    * `onjoin`: Shows after the player joins the server.
    * `onresourcepack`: Shows after the player successfully loads the server's resource pack.
    * `both`: Triggers on both events.
* `persession`: If `true`, the ads will only show once per player's server session.
* `permission`: The permission node needed for the `/welcomeads reload` command.
* `global-background`: Sets a default background for all inventories. This can be overridden on a per-inventory basis in `inventory.yml`.

### 2. `container.yml` - Page Sequences

Containers are chains or sequences of inventories. This allows you to create multi-page menus. (animation)

```yaml
container:
  welcome-1:
    permission: "welcomeads.open.welcome1"
    delay: 100
    loop: true
    inventory:
      - "welcome1"
      - "welcome2"
      - "welcome3"
  welcome-2:
    permission: "welcomeads.open.welcome2"
    delay: 100
    loop: false
    inventory:
      - "welcome3"
```
* `permission`: Permission required for a player to see this container.
* `delay`: The delay in ticks between each page (inventory) in the sequence.
* `loop`: If `true`, the inventory sequence will restart from the beginning after the last page.
* `inventory`: A list of inventory IDs (from `inventory.yml`) to be displayed in order.

### 3. `inventory.yml` - Page Content & Items

This is where you design the visual content of each page.

```yaml
inventory:
  'welcome1':
    force: true
    title: "%img_welcomeads_page_1%"
    background: 
      text: "&0%img_welcomeads_shift_l_1536%&e%img_welcomeads_background%&0%img_welcomeads_shift_l_1014%"
      fadein: 0
      stay: 0
      fadeout: 10
    events:
      "onInventoryClose":
        commands:
        - "[console]msg <player> Closing the welcome ads!"
      "onInventoryOpen":
        commands:
        - "[console]msg <player> Opening the welcome ads!"
    items:
      '1':
        material: "PLAYER_HEAD"
        slot: 48
        name: "&aPlayer Profile"
        lore:
        - "&r"
        - "&7Name: &a%player_name%"
        - "&fThanks for being part of our Community!"
        flags:
        - "HIDE_ENCHANTS"
        enchantments:
        - "SHARPNESS:1"
        commands:
        - "[console]welcomeads open welcome-2 <player>"
      '2':
        material: "POTION"
        slot: 50
        dyes:
        - "0:255:0"
```

#### **Inventory Settings**
* `force`: If `true`, the player cannot close the GUI manually.
* `title`: The title of the inventory window. Can use placeholders.
* `background`: Overrides the `global-background` for this specific page.
* `items`: The list of items to display in this GUI.
* `events`: The command to run on closing/opening event.

#### **Item Settings**
* `material`: The item's material type.
* `slot`: The inventory slot for the item (0-53).
* `name` & `lore`: The display name and description of the item. Supports color codes and placeholders.
* `modeldata`: The `CustomModelData` value for resource packs.
* `flags`: Hides item metadata (e.g., `HIDE_ENCHANTS`, `HIDE_DYE`).
* `enchantments`: Adds a glowing effect to the item.
* `dyes`: Applies an RGB color to leather armor or potions. The format is a string like `"R:G:B"`.
* `commands`: A list of actions to run when the item is clicked.

#### **Item Commands**
```yaml
commands:
 - "[console]eco give <player> 100"         # Run a command as the server console.
 - "[player]spawn"                          # Make the player run a command.
 - "[close]"                                # Close the inventory.
 - "[message]&aHello, <player>!"            # Send a message to the player.
 - "[sound]minecraft:ui.toast.in <player>"  # Play sound to a the player.
```

#### **Events Setting**
You can use commands from **Item Commands**.
Available events:
- "onInventoryClose"
- "onInventoryOpen"

### 4. `lang.yml` - Language & Messages

This file controls all text and command feedback shown to players and admins.

```yaml
cmd-inv-playernotfound: "&7[&e!&7] &fPlayer not found."
cmd-pl-reload: "§7[§a!§7] §fConfiguration reloaded successfully!"
cmd-perm-none: "§7[§c!§7] §fYou do not have permission to use this command."
```
You can edit any message using standard Minecraft color codes (`&` or `§`).

---

## Placeholders

WelcomeAds supports placeholders to show dynamic information.

* `%player_name%`: Displays the player's name.
* `%img_*%`: These are custom placeholders for displaying images from a resource pack (e.g., `%img_welcomeads_page_1%`).
* Any placeholders from **PlaceholderAPI** are also supported if you have it installed.

---

## Examples

Here is a full example of a two-page welcome sequence using the new configuration structure.

#### `config.yml`
```yaml
joinpage: "main_welcome"
loadtype: "onjoin"
persession: true
permission: "welcomeads.reload"
global-background: 
  text: "&0%img_welcomeads_shift_l_1536%&e%img_welcomeads_background%&0%img_welcomeads_shift_l_1014%"
  fadeout: 10
```

#### `container.yml`
```yaml
container:
  main_welcome:
    permission: "welcomeads.open.welcome1"
    delay: 200 # 10 seconds
    loop: false
    inventory:
      - "welcome_page_1"
      - "welcome_page_2"
```

#### `inventory.yml`
```yaml
inventory:
  'welcome_page_1':
    force: true
    title: "%img_welcomeads_page_1%"
    items:
      'player_profile':
        material: "PLAYER_HEAD"
        slot: 49
        name: "&aWelcome, %player_name%!"
        lore:
        - "&7Click to continue!"
        commands:
        - "[console]welcomeads open main_welcome <player>" # This is just an example to manually advance
  'welcome_page_2':
    force: false
    title: "%img_welcomeads_page_2%"
    items:
      'rules_item':
        material: "BOOK"
        slot: 22
        name: "&aServer Rules"
        lore:
        - "&71. Be respectful."
        - "&72. No cheating."
      'close_button':
        material: "BARRIER"
        slot: 49
        name: "&cClose"
        commands:
        - "[close]"
```