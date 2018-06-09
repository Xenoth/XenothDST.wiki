XenothDST should run with other mords without any technical and gameplay issues.<br>

But the [Xenoth's perk](https://github.com/Xenoth/XenothDST/wiki/Gameplay#perks), Nudist and Animal's Lover, are both based on the vanilla game's chest equip-able items and pacific/neutral animals.<br>

What if you have installed another equip-able chest item ?<br>
Or an animal that Xenoth would not hurt ?<br>

Then you must update this file ```Xenoth\scripts\tuning_xenoth.lua```.

* [How to edit tuning for Nudist](#adding-an-equipable-item-which-doesnt-dress-xenoth)
* [How to edit tuning for Animal's lovers](#adding-a-passiveneutral-animal)

## Adding an equip-able chest item which doesn't dress Xenoth
Equip-able chest item into Don't Starve together encompass many kind of items, from armors to items...<br>
To check that Xenoth is naked, it will check if this item is contained into a set of allowed items, this variable is ```XENOTH_BODY_ITEMS_NOT_DRESSING```.<br>
So if you have installed an item such as an armor, there is nothing you need to do, but for an item such as an amulet named ```Beefalo Amulet``` you'll need to append the full name item into the array:<br>
```lua
XENOTH_BODY_ITEMS_NOT_DRESSING =
    {
      "Backpack",
      "Life Giving Amulet",
      "Chilled Amulet",
      "Nightmare Amulet",
      "Magiluminescence",
      "The Lazy Forager",
      "Construction Amulet",
      "Beefalo Amulet",
    },
 ```
## Adding a passive/neutral Animal
Animal's Lover perk works like Nudist explained [above](#adding-an-equipable-item-which-doesnt-dress-xenoth).<br>
A set of Animals that Xenoth wont hurt and kill named ```XENOTH_ANIMALS_WONT_HURT ``` is located into the same script file ```Xenoth\scripts\tuning_xenoth.lua```.<br>
So what if you have installed cute mobs named ```Cockatiel``` ? Append the full name of this mob into the array:
```lua
XENOTH_ANIMALS_WONT_HURT =
    {
      "Bee",
      "Pig Man",
      "Koalefant",
      "Smallish Tallbird",
      "Tallbird",
      "Smallbird",
      --"Splumonkey",
      "Slurtle",
      "Beefalo",
      "Domesticated Beefalo",
      "Baby Beefalo",
      "Pengull",
      "Bunnyman",
      "Rabbit",
      "Rock Lobster",
      "Redbird",
      "Crow",
      "Snowbird",
      "Chester",
      "Gobbler",
      "Snurtle",
      "Butterfly",
      "Mandrake",
      "Cockatiel",
    },
```
## Warning
You must update this file for all players and the host on the server?
(Must try)