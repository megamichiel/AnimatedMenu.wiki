# Items
Items are fairly simple to add. On the [Menus](Menus#items) page you can see how to add items. For the sake of simplicity, I will not be indenting the item examples on this page. So:
```YAML
Slot: 1
Material: 'diamond-sword:1:0'
Name: '&bDiamond Sword'
```
Would in the menu's .yml file be:
```YAML
Items:
- Slot: 1
  Material: 'diamond-sword:1:0'
  Name: '&bDiamond Sword'
...
```
Or:
```YAML
Items:
  diamondSword:
    Slot: 1
    Material: 'diamond-sword:1:0'
    Name: '&bDiamond Sword'
...
```

## Slot or X/Y
The **Slot** to put this item in. You can also use **X** and **Y** instead, to specify the item's horizontal and vertical position, respectively. Instead of X and Y, you could also use '\<X\>, \<Y\>' in the Slot.
```YAML
Slot: 23
# OR
X: 5
Y: 3
# OR
Slot: '5, 3'
```
With **AnimatedMenu Plus**, the slot can also be a list, a range (\<from\>-\<to\>) and supports placeholders. It it animatable as well.  
You can also use special placeholders, which include:
* \{first_empty_\<from\>\}: First empty slot, starting at \<from\> (from is optional)
* \{last_empty_\<from\>\}: Last empty slot, starting at \<from\> (from is optional)
* \{random_\<from\>_\<to\>\}: Random slot between \<from\> and \<to\> (from and to are optional)
* \{random_empty\}: Random empty slot
* \{highest_amount\} and \{lowest_amount\}: First empty slot or before an item with a lower (if highest_amount) or higher (if lowest_amount) amount than this one (shifts each item 1 place to the right).
* \{highest\}: 
* \{highest_weight\} and \{lowest_weight\}: Same as above, but comparing [weights](#weight) instead of amounts.
```YAML
Slot:
# This will put the item in slots 1-9, 14, the first empty slot in the menu and will put an item each second in either 10, 11 or 12
- '1-9'
- 14
- '\{first_empty\}'
- 1: 10
  2: 11
  3: 12
  Delay: 1s
```

## Weight(-Delay) (AnimatedMenu Plus)
The **Weight** of the item, to be used with the [Slot](#slot) placeholders. Simply a number that supports placeholders. 
 **Weight-Delay** specifies the delay between Weight updates.
```YAML
Weight: '%player_health%'
Weight-Delay: '5s'
```

## State(s) and State-Delay (AnimatedMenu Plus)
A very useful feature, that allows you to have completely different items based on placeholders. The **State** key specifies the current state and supports placeholders and **State-Delay** specifies the delay between state updates. The keys of the sub-sections of **States** also support placeholders, and in these you put standard item. values. Any keys apart from _State_, _States_ and _State-Delay_ are loaded as default values into the sub-sections of States.  
__State__ also accepts values with specific prefixes, each resulting in either 'yes' or 'no':
* **'permission: \<permission\>'** - whether the player has a permission
* **'money|points|gems|tokens|coins: \<value\>'** - whether the player has at least a certain amount of a specific currency. | means or
* **'level: \<level\>'** - whether the player is at least a certain level
Note that every key **except for** [Slot](#Slot) and [Weight](#Slot) can be used in the sub-sections. These need to be specified at the base item.
```YAML
Slot: 5
# Gets loaded in both States
Name: '&6Bed Wars 1'
Frame-Delay: 5s
# Obtain the motd of a server
State: '%animatedmenu_motd_localhost:25565%'
# Update state every 5 seconds
State-Delay: 5s
States:
  '&cIn Game':
    Material: 'wool:%animatedmenu_onlineplayers_localhost:25565%:red'
    Lore:
    - '&cIn Game'
  '&aWaiting':
    Material: 'wool:%animatedmenu_onlineplayers_localhost:25565%:green'
    Lore:
    - '&aWaiting'
    - '&7Click to join'
    Commands:
    - 'server: bedwars1'
  offline:
    Material: 'wool:1:red'
    Lore:
    - '&cOffline'
```

## Frame-Delay
Delay at which to move to the next frame in an item's animatable values. In AnimatedMenu Plus, this can be overridden at each animatable by putting "Delay" in the sub-section. You can find it in the examples of the key.
```YAML
Frame-Delay: 100
# OR, with AnimatedMenu plus
Frame-Delay: 5s
```

## Refresh-Delay
Delay at which to refresh the item. [Frame-Delay](Frame-Delay) also causes the item to refresh, but this can be used to refresh it faster to, for example, update placeholders.
```YAML
Refresh-Delay: 100
# OR, with AnimatedMenu plus
Refresh-Delay: 5s
```

## Material
The Material of the item, format \<type\>:\<amount\>:\<data-value\> (\<amount\> and \<data-value\> are optional). Is Animatable and supports placeholders (both in Plus and free version).  
AnimatedMenu Plus makes it possible to use named data values. For that, see 'data-values.yml' in the 'AnimatedMenu Plus' folder
```YAML
# 1 diamond sword with a data value of 50
Material: 'diamond-sword:1:50'
# OR
Material:
  1: 'wool:1:5'
  2: 'wool:1:14'
  # With AnimatedMenu Plus
  Delay: 5s
# OR, with AnimatedMenu Plus
Material: stained-glass-pane:1:gray
```

## Name
The item's display name. Is animatable and supports placeholders (both in Plus and free version).
```YAML
Name: '&a%player_name%'
# OR
Name:
  1: '&aI am green'
  2: '&cI am red'
  # With AnimatedMenu Plus
  Delay: 1s
```

## Lore
The item's lore. Is animatable and supports placeholders (both in Plus and free version).  
AnimatedMenu Plus makes it possible to have "modules" in the lore. These are basically sub-lores and make it easier to only animate certain parts of the lore.  
By putting 'file: \<filename\>' in a line, an image is loaded from "plugins/AnimatedMenu(Plus)/images" and put into the lore.  
AnimatedMenu Plus also supports image sections for even more customization. See the second YML snippet (third example)
```YAML
Lore:
- '&aLore line 1'
- '&bLore line 2'
- 'file: file.png'
# OR
Lore:
  1:
  - '&aLore line 1'
  - '&bLore line 2'
  2:
  - '&bLore line 1'
  - '&aLore line 2'
  Delay: 2s
```
Or, with AnimatedMenu Plus:
```YAML
Lore:
- '&aLore line 1'
- 1:
  - '&bLore line 2'
  2:
  - '&cLore line 2'
  Delay: 5s
- 1: '&dLore line 3'
  2: '&eLore line 3'
  # 2.5 seconds
  Delay: 2s10t
- Image: somefile.gif
  # Supports folders as well. This will load all image files inside of the folder (including gifs)
- Image: somefolder
  # Pixel character
  Pixel: '[]'
  # Transparent pixel value
  Transparent: '&0[]'
  # Blank line at the end of smaller images, for when multiple images from the folder have different heights.
  Blank: '&0-----------'
  # Delay between moving to the next image
  Delay: 20
  # When set to true, will pick a random image from the images instead of cycling through them.
  Random: true
```

## Enchantments
List of enchantments, in format \<name\>:\<level\> (\<level\> is optional). Supports both /enchant and [Spigot](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html) names.  
In AnimatedMenu Plus, this is animatable and the level supports placeholders.
```YAML
Enchantments:
- unbreaking:3
- efficiency:5
# OR, with Animated Menu Plus
Enchantments:
  1:
  - unbreaking:3
  2:
  # For every 10 levels the player has, give it an extra efficiency level
  - 'efficiency:\(:#:%player_level% / 10)'
  Delay: 5s
```

## Color
Leather armor color. Animatable with AnimatedMenu Plus.  
Format is either 'R, G, B' (where R, G and B can be a value between 0 and 255) or 'RRGGBB' (hex color value, in a color picker it usually starts with a #)
```YAML
# Red
Color: '255, 0, 0'
# OR, with AnimatedMenu Plus
Color:
  # Red
  1: '255, 0, 0'
  # Green
  2: '00FF00'
  # Blue
  3: '0000FF'
  Delay: 5s
```

## Skull-Owner (previously SkullOwner)
The owner of a skull. Supports placeholders and with AnimatedMenu Plus is animatable.  
Can be one of the following:
* 'hdb:<id>' - [HeadDatabase](https://www.spigotmc.org/resources/head-database-10-000-heads.14280/) Head
* Player UUID - Can be both with or without hyphens
* Player Name
* Base64 encoded skin texture data  
In a give command: `/give @p skull 1 3 {SkullOwner:{Id:"0461c835-179c-473a-9c1a-90133873ef86",Properties:{textures:[{Value:"eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZTgxYTM5OWU0ZDJlOGYxYTgyOGUxYzRiYzRjYTk5ZWZlZDE1MDhmM2Y0MjFkOTg4NzQ3MjlhZTY0ZDgzIn19fQ=="}]}}}` it would be `eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvZTgxYTM5OWU0ZDJlOGYxYTgyOGUxYzRiYzRjYTk5ZWZlZDE1MDhmM2Y0MjFkOTg4NzQ3MjlhZTY0ZDgzIn19fQ==`
* Skin URL
```YAML
Skull-Owner: 'Notch'
# OR
Skull-Owner: '%player_uuid%'
# OR, with AnimatedMenu Plus
Skull-Owner:
  1: 'hdb:1234'
  2: 'hdb:5678'
  Delay: 5s
```

## Egg-Type
Spawn Egg [Entity Type](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/entity/EntityType.html). Animatable in AnimatedMenu Plus

## Banner-Pattern (previously BannerPattern)
Banner or shield pattern. Animatable with AnimatedMenu Plus.  
To design a banner pattern, go to [Miners Need Cool Shoes](https://www.needcoolshoes.com/banner) and make it the way you want. Then, copy the text marked below into the config value:
![Image](https://camo.githubusercontent.com/3f23e2e133be91d6c3120c4ee38d1d623255d280/68747470733a2f2f692e6779617a6f2e636f6d2f38353166346537336132353361656565666335333962616163333835626261332e706e67)
```YAML
Banner-Pattern: 'paaxawaCai'
# OR, with AnimatedMenu Plus
Banner-Pattern:
  1: 'paaxawaCai'
  2: 'paaimoet'
  Delay: 10s
```

## Fireworks-Color
Firework charge color. Has the same format as [Color](#color) and is also animatable with AnimatedMenu Plus

## Hide-Flags
Item hide flags. Is animatable with AnimatedMenu Plus.  
Can be either:
* A number, same as [Items HideFlags](https://minecraft.gamepedia.com/Tutorials/Command_NBT_tags#Items). From the page: `{HideFlags:1-63} (1 = Enchantments, 2 = Attributes modifiers, 4 = Unbreakable, 8 = CanDestroy, 16 = CanPlaceOn, 32 = Others, such as potion effects & shield pattern info)`
* A comma-separated list of hide flag names, based on bukkit names: _enchants_, _attributes_, _unbreakable_, _destroys_, _placed\_on_ and _potion\_effects_.
```YAML
Hide-Flags: 63
# OR
Hide-Flags: 'enchants, unbreakable'
# OR, with AnimatedMenu Plus
Hide-Flags:
  1: 63
  2: 'enchants, unbreakable'
  Delay: 5s
```

## View-Permission (previously Hide-Permission)
Permission required to view the item. Supports placeholders. Start with '-' to negate the effect (only show the item if the player doesn't have the permission).
```YAML
View-Permission: 'some.item.permission'
# OR
View-Permission: '-some.item.permission'
```

## View-Script (previously Hide-Script) (AnimatedMenu Plus)
Some JavaScript code that should return true if the player is allowed to see the item. Supports placeholders. Note that pieces of text should be surrounded by ""s. This does not include numbers, however!  
```YAML
# Numbers, so no ""s
View-Script: '%vault_eco_balance% > 20'
# World name, so ""s
View-Script: '"%player_world%" == "world"'
```

## Unbreakable
When set to _true_, this item will not show a durability bar. Combined with [Hide-Flags](#hide-flags) set to _unbreakable_, this can be useful for showing custom items in the menu.  
If you are using AnimatedMenu Plus and [NBT](#nbt-animatedmenu-plus) is set, this value will be ignored.
```YAML
Unbreakable: true
# Optional, to hide the blue "Unbreakable" line added to the item
Hide-Flags: unbreakable
```

## NBT (AnimatedMenu Plus)
An animatable section of custom NBT values. This can be used to add things that do not (currently) have a dedicated config option. This works in the same way as minecraft NBT, except now it's in YAML format.  
Normally, you could have this:
```
{AttributeModifiers:[0:{AttributeName:"...",Name:"...",Amount:0,Operation:0}, 1:{AttributeName:"...",Name:"...",Amount:1,Operation:1,UUIDLeast:5271890,UUIDMost:1287355}]}
```
In YAML, this would become:
```YAML
NBT:
  AttributeModifiers:
  - AttributeName: '...'
    Name: '...'
    Amount: 0
    Operation: 0
  - AttributeName: '...'
    Name: '...'
    Amount: 1
    Operation: 1
    UUIDLeast: 5271890
    UUIDMost: 1287355
```

## Click-Handlers
An item's click handlers. The keys to use here is explained in detail on the [Click Handlers](Click-Handlers) page.  
This section can be used in a couple of ways:  
As a group of sub-sections:
```YAML
Click-Handlers:
  first:
    Click-Type: left
    Commands:
    - ...
  second:
    Click-Type: right
    Commands:
    - ...
```
As a list:
```YAML
Click-Handlers:
- Click-Type: left
  Commands:
  - ...
- Click-Type: right
  Commands:
  - ...
```
Or, in the item itself, in case you need only 1 click listener:
```YAML
Slot: ...
Material: ...
Name: ...
Click-Type: left
Commands:
- ...
```