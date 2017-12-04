# Menus
When the plugin first enables, a folder will be created in the "plugins" folder called either "AnimatedMenu" or "AnimatedMenuPlus" depending on whether you have the free or premium plugin. In here, you will find another folder called "menus" in which a few default .yml menus are found (at the time of writing, "example.yml" and "plus-example.yml"). You can copy/paste menus or create a new file (make sure it ends with .yml or the plugin will not load it).  
A simple menu might look like this:  
```YAML
Title: '&6Menu Title'
# Optional
Menu-Type: chest
Rows: 5
Items:
- ...
```
There are however tons more options to add to the file. These are described in detail on this page.

## Title(-Update-Delay)
This is the message that shows up at the top. This can be animated and supports placeholders.
```YAML
Title: '&6%player_name%'
# OR
Title:
  1: '&aTitle #1'
  2: '&bTitle #2'

# Optional, defaults to 20. Delay between title updates.
Title-Update-Delay: 40
# OR
Title-Update-Delay: 2s
```
I recommend not setting **Title-Update-Delay** to a super low value because updating the title is a little bit hacky. It's stable but every time the title is updated all items are sent again, so if it updates a lot it can cause a bit of lag.

## Menu-Type and Rows
**Menu-Type** specifies the type of the menu. If set to _chest_, you can use **Rows** to specify the amount of rows the chest can have. Possible values: _hopper_, _dispenser_, _dropper_, _workbench_.  
With **AnimatedMenu Plus**, if a menu type is currently not available, you can also use "custom:[type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/inventory/InventoryType.html):[minecraft_name](http://wiki.vg/Inventory)"
```YAML
# Optional, defaults to chest.
Menu-Type: chest
# Optional, defaults to 6. Only used when Menu-Type is chest
Rows: 3
# OR, if you have AnimatedMenu Plus
Menu-Type: 'custom:brewing:minecraft:brewing_stand'
```

## Permission(-Message)
A **Permission** required to open this menu. If a player does not have this permission and tries to open the menu, they are sent the message at **Permission-Message** (which supports placeholders).
```YAML
Permission: 'some.random.permission'
# Optional
Permission-Message: '&cYou are not allowed to open that menu!'
```

## Menu-Opener (with Item, Name, Lore and/or Slot)
An item with which to open a menu.
```YAML
Menu-Opener:
  Item: 'compass'
  Name: '&6Server Selector'
  Lore:
  - '&aClick me!'
  # Put it in slot 5 on player join. Careful! Overrides the item currently in that slot!
  Slot: 5
# OR (Old and ugly, I recommend the above one)
Menu-Opener: 'compass'
Menu-Opener-Name: '&6Server Selector'
Menu-Opener-Lore:
- '&aClick me!'
Menu-Opener-Slot: 5
```

## Open-On-Join
If set to _true_, this menu opens when a player joins.
```YAML
Open-On-Join: true
```

## Open-Sound
A sound to play when the menu opens (format '\<soundname\> \<volume\> \<pitch\>' where \<volume\> and \<pitch\> are optional)  
\<soundname\> can be one of [the spigot sounds](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) or [the minecraft sounds](http://www.minecraftforum.net/forums/mapping-and-modding-java-edition/mapping-and-modding-tutorials/1571574-all-minecraft-playsound-file-names)
```YAML
Open-Sound: 'ENTITY_BAT_TAKEOFF 1 2'
OR
Open-Sound: 'ENTITY_BAT_TAKEOFF'
```

## Hide-From-Command
If set to _true_, this menu will not show up in /animatedmenu open/item
```YAML
Hide-From-Command: true
```

## Command (with Name, Usage, Description and/or Fallback)
A command to open the menu with.
```YAML
Command: 'selector; compass'
# OR
Command:
  Name: 'selector; compass'
  # Optional, command usage
  Usage: '/\<command\>'
  # Optional, command description
  Description: 'Open the navigation menu'
  # Optional fallback command, for when too many arguments were used or the executor is not a player.
  # Lines up with Name, so 'say' is fallback for 'selector' and 'me' is fallback for 'compass'
  # For example, '/compass I like trains' will execute '/me I like trains'
  Fallback: 'say; me'
```

## Click-Delay
Time to wait before clicking any item in the menu again.
```YAML
Click-Delay: 100
# OR
Click-Delay: 5s
```

## Items
List of [Items](Items). This accepts two methods:
```YAML
# Newer method, list of sections. This method keeps a file a bit smaller.
Items:
- Material: 'diamond-sword'
  Name: '&bItem 1'
  Slot: 1

- Material: 'gold-sword'
  Name: '&eItem 2'
  Slot: 2

# Older method, sub-sections. This method makes it easier to fix any problems with an item, as the console will show the sub-section's name instead of a position in the list. It also allows you to search for a certain item (usually CTRL+F).
Items:
  diamondSword:
    Material: 'diamond-sword'
    Name: '&bItem 1'
    Slot: 1

  goldSword:
    Material: 'gold-sword'
    Name: '&eItem 2'
    Slot: 2
```

## Worlds (AnimatedMenu Plus)
Comma-separated list of worlds this menu can be opened in. Start with ! to use a world blacklist instead of whitelist
```YAML
# Make the menu openable in world, world_nether and world_the_end
Worlds: 'world, world_nether, world_the_end'
# Make the menu openable in every world except for lobby
Worlds: '!lobby'
```

## View-Script (AnimatedMenu Plus)
JavaScript code that should return true if the player is allowed to open the menu. Supports placeholders. Note that when you want to use text (with placeholders too), you should surround it with ""s. This is for **text** only, not numbers.
```YAML
# Only open when the player has at least $100
View-Script: '%vault_eco_money% >= 100'
# Only open when the player has name 'megamichiel'
View-Script: '"%player_name%" == "megamichiel"'
```

## Open-Commands and Close-Commands (AnimatedMenu Plus)
Commands to execute when the menu opens/closes. See [Click-Handlers Commands](Click-Handlers#user-content-commands) for full documentation
```YAML
Open-Commands:
- 'sound: ENTITY_BAT_TAKEOFF 1 2'
```

## Auto-Close (AnimatedMenu Plus)
Time after which to automatically close the menu.
```YAML
Auto-Close: 200
# OR
Auto-Close: 10s
```

## Sql-Await and Wait-Message (AnimatedMenu Plus)
List of AnimationLib sql queries to refresh before opening the menu. How-to coming soon

## Save-Navigation (AnimatedMenu Plus)
When set to _true_, the menu will re-open the last menu the player had open after navigating through the menu. Can be useful in shops with multiple pages or categories.
```YAML
Save-Navigation: true
```

## Open-Animation (AnimatedMenu Plus)
Animation to play when putting items in the menu (in format '\<animation\>:\<speed\>' where \<speed\> is optional).  
\<animation\> can be one of: down, up, right, left, down-right, up-left, down-left, up-right, out, in, snake-down, snake-up, snake-right, snake-left
```YAML
Open-Animation: out
# OR
Open-Animation: snake-down:0.5
```

# Empty-Item (with Single) (AnimatedMenu Plus)
Item to put in empty slots. Has the same format as [Items](Items) (without Slot). It also gets an extra key: **Single**. With this set to _true_, a single item will be loaded for each empty item in the menu to slightly improve performance. Note that frame updates will still cause a new item to be loaded.
```YAML
Empty-Item:
  Material: 'stained-glass-pane:1:gray'
  Name: '&7'
  # Optional
  Single: true
```