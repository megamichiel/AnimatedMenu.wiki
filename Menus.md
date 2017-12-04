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
A sound to play when the menu opens (format '<soundname> <volume> <pitch>' where <volume> and <pitch> are optional)  
<soundname> can be one of [the spigot sounds](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Sound.html) or [the minecraft sounds](http://www.minecraftforum.net/forums/mapping-and-modding-java-edition/mapping-and-modding-tutorials/1571574-all-minecraft-playsound-file-names)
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

