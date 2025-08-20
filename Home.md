# Configuration

You need to respect this format: allowedfaction1,allowedfaction2/allowedclass1,allowedclass2

![preview](https://i.ibb.co/Tq4xGQSc/Screenshot-from-2025-08-16-17-45-11.png)

# How to set an item as faction item
```lua
item:SetData("factionitem", true)
```
now this item cant go inside a container/bag , cant be dropped or traded.

To add items to certain factions/classes add that code inside your faction/classe

```lua 

FACTION.items = {
"ar2",
"357",
"pistol",
"melon",
"melon",
"melon",
"melon",
}


CLASS.items = {
"crowbar",
"357ammo"
}
```