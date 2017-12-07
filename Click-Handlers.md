Click Handlers are key to making your menu interactive. How to add click handlers to items are described on [the Items page](Items#click-handlers), but the actual keys can be found here.

## Click-Type
Can be either a comma-separated list of _left_, _right_ and _middle_, _all_ for all of them or _both_ for only _left_ and _right_. Default value is _both_
```YAML
Click-Type: left
Click-Type: right, middle
Click-Type: all
Click-Type: both
```

## Shift-Click
Can be either _true_, _false_ or _both_. Default value is _both.
```YAML
Shift-Click: true
Shift-Click: false
Shift-Click: both
```

## Commands
List of commands to execute. Is animatable and supports placeholders. You can start it with a variety of prefixes for different actions:
* Start with nothing to let the player execute the command.
* **chat:** - Make the player chat a message.
* **console:** - Make the console execute a command.
* **message:** - Send the player a message
* **op:** - Make the player execute a command as op.
* **broadcast:** - Broadcast a message to the entire server
* **menu:** - Make the player open a menu
* **give:** - Give an item to the player. Same format as [Item](#Item)
* **server:** - Send the player to a BungeeCord server.
* **tellraw:** - Send a raw (json) message to the player. Same as in [/tellraw command](https://www.minecraftjson.com/)
* **sound:** - Play a sound to the player, same format as [Open-Sound](Menus#open-sound)
* **action:** - Make the player perform an [ActionAPI](https://www.spigotmc.org/resources/actionapi.16346/) command.
  
Some commands are only in AnimatedMenu Plus:
* **bungeeplayer:** - Make the player perform a command on the BungeeCord proxy. This requires AnimatedMenu Plus to also be in the BungeeCord's plugins folder. (No further setup required)
* **bungee:** - Make the BungeeCord proxy console perform a command. This also required AnimatedMenu Plus to be in the BungeeCord's plugin folder.
* **script:** - Execute some JavaScript code.
* **sql:** - Perform an SQL query (tutorial coming soon)

```YAML
Commands:
- 'say Hi everybody!'
- 'console: tellraw %player_name% {"color":"blue","text":"Hi there!"}'
- 'tellraw: {"color":"blue","text":"Hi there!"}'
# OR
Commands:
  1:
  - '&aThis is the first message!'
  2:
  - '&bThis is the second message!'
  Random: true
```

## Permission(-Message)
**Permission** specifies a permission required to use this click handler. Supports placeholders.
**Permission-Message** specifies a message to send if the player doesn't have **Permission**. Supports placeholders. Default value is '&cYou are not permitted to do that!'
```YAML
Permission: 'some.random.permission'
Permission-Message: '&cYou are not allowed to do this, %player_name%!'
```

## Bypass-Permission
If the player has this permission, they won't have to pay for things like Price or Points. Supports placeholders.
```YAML
Bypass-Permission: 'some.bypass.permission'
```

## Close
Can be either _always_, _on-success_ (only when the player was allowed to click the item), _on-failure_ (if the player was not allowed to click the item) or _never_ (default value).
```YAML
Close: on-success
```

## Click-Delay and Delay-Message
**Click-Delay** specifies the time to wait between clicks of this item.
**Delay-Message** specifies the message to send if the delay is not yet over. It supports a couple of special placeholders:
* **\{delay_ticks_total\}** - Total ticks left
* **\{delay_ticks\}** - Ticks left in the second
* **\{delay_seconds_total\}** - Total seconds left
* **\{delay_seconds\}** - Seconds left in the minute
* **\{delay_minutes_total\}** - Total minutes left
* **\{delay_minutes\}** - Minutes left in the hour
* **\{delay_hours_total\}** - Total hours left
* **\{delay_hours\}** - hHours left in the day
* **\{delay_days_total\}** - Total days left
* **\{delay_days\}** - Days left in the week
* **\{delay_weeks\}** - Total weeks left
```YAML
Click-Delay: 5s
Click-Delay: 5h30m

Delay-Message: '&cYou cannot do this for another \{delay_hours\}hours, \{delay_minutes\} minutes and \{delay_seconds\} seconds'
```

## Requirement-Script and Script-Message
**Requirement-Script** is some JavaScript code that should return true if the player is allowed to click the item. Supports placeholders. Note that when you want to use text (with placeholders too), you should surround it with ""s. This is for text only, not numbers.  
**Script-Message** is the message to send when this returns false. Default is '&cYou are not permitted to do that!'
```YAML
# Only open when the player has at least $100
Requirement-Script: '%vault_eco_money% >= 100'
# Only open when the player has name 'megamichiel'
Requirement-Script: '"%player_name%" == "megamichiel"'
```

## Price(-Message)
**Price** specifies the Vault money required for this click handler. **Price-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have enough money for that!'
```YAML
Price: 50
Price-Message: '&cYou need at least $50 for that!'
```

## Points(-Message)
**Points** specifies the PlayerPoints required for this click handler. **Points-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have points money for that!'
```YAML
Points: 100
Points-Message: '&cYou need at least 100 points for that!'
```

## Gems(-Message)
**Gems** specifies the Gems required for this click handler. **Gems-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have enough gems for that!'
```YAML
Gems: 30
Gems-Message: '&cYou need at least 30 gems for that!'
```

## Tokens(-Message)
**Tokens** specifies the Vault money required for this click handler. **Tokens-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have enough tokens for that!'
```YAML
Tokens: 43
Tokens-Message: '&cYou need at least 43 tokens for that!'
```

## Coins(-Message)
**Coins** specifies the Vault money required for this click handler. **Coins-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have enough coins for that!'
```YAML
Coins: 420
Coins-Message: '&cYou need at least 420 coins for that!'
```

## Exp(-Message)
**Exp** specifies the experience required for this click handler. Start with an 'L' to specify an experience level instead of experience points. **Exp-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have enough exp for that!'
```YAML
Exp: 500
Exp-Message: '&cYou need at least 500 experience for that!'
# OR
Exp: L30
Exp-Message: '&cYou need at least 30 experience levels for that!'
```

## Item(-Message) (AnimatedMenu Plus)
**Item** specifies the item required for this click handler, in format "\<type\>:\<amount\>:\<data value\> \<nbt\>" (amount, data value and nbt are optional). **Item-Message** specifies a message to send when the player doesn't have enough money. Default value is '&cYou don't have enough of that item!'
```YAML
Item: 'diamond:64'
Item-Message: '&cYou need at least 64 diamonds for that!'
# OR
Item: 'diamond-sword:1:0 {display:{Name:"&5Special Diamond Sword"},ench:[{id:34,lvl:3}]}'
Item-Message: '&cYou don't have the &5Special Diamond Sword&c!'
```