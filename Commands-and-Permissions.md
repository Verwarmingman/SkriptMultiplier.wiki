# 1. Personal Multipliers
## 1.1 Commands and Permissions
These commands are based on permissions. The basic command can be performed by anyone. The others require special admin permissions.

**View Players Multiplier**

The command _/multiplier or /multi_ opens up the basic multiplier GUI. Select the booster of your choice and continue in the specific booster menu.
Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. 

```
Command: /multiplier or /multi
Permission: None

Command: /multiplier <offline player> or /multi <offline player>
Permission: multiplier.admin
```

**Add Player Multiplier**

The command _/addmultiplier or /addmulti_ allows you to give a specific, online player a specific multiplier. Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. The time needs to be entered in seconds

```
Command: /addmultiplier <player> <money, exp or mobcoin> <multiplier> <seconds> or /addmulti <player> <money, exp or mobcoin> <multiplier> <seconds>
Permission: multiplier.add

Example: /addmulti Verwarmingman exp 2.75 100
Result: Verwarmingman received a 2.75x exp multiplier for 1m40s
```

**Set Player Multiplier**

The command _/setmultiplier or /setmulti_ allows you to set a specific multiplier for a specific, online player. Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. The time needs to be entered in seconds

```
Command: /setmultiplier <player> <money, exp or mobcoin> <multiplier> <seconds> or /etsmulti <player> <money, exp or mobcoin> <multiplier> <seconds>
Permission: multiplier.set

Example: /setmulti_ Verwarmingman exp 2.75 100
Result: Verwarmingman's 2.75x exp multiplier time has been set to 1m40s
```

**Give Multiplier Item**

The command _/givemultiplier or /givemulti_ allows you to give a booster item for a specific multiplier to a specific, online player. Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. The time needs to be entered in seconds

```
Command: /givemultiplier <player> <money, exp or mobcoin> <multiplier> <seconds> <amount> or /givemulti_ <player> <money, exp or mobcoin> <multiplier> <seconds> <amount>
Permission: multiplier.give

Example: /givemulti Verwarmingman exp 2.75 100 1
Result: Verwarmingman received 1x 2.75x exp multiplier booster item for 1m40s
```