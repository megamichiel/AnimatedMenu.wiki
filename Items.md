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