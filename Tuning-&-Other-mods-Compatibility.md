XenothDST should run with other mords without any technical and gameplay issues.<br>
Indeed, the Nudist and Animal's Lover perks are bothed based on the vanilla game's items.<br>
So there are two points you should care:
* [You have installed an Equipable Item](#adding-an-equipable-item-which-doesnt-dress-xenoth)
* [You have installed a NPC](#adding-a-passiveneutral-animal)

And for both case you may need update Xenoth's tuning file:
```bash
Xenoth/scripts/tuning_xenoth.lua
```

## Adding an equipable item which doesn't dress Xenoth
If you have installed such a mod, like another amulet named "Beefalo Amulet".<br>
You agree that wearing an amulet should not dress Xenoth, then you need to locate this block and append your item's fullname:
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
If your game runs with custom cute animals named such as "Cockatiel".<br>
To stay logical with the Animal's Lover perk of Xenoth, you should edit this block in the same script file and append the custom mob fullname such as:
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