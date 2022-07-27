# 1. Global Multipliers
## 1.1 Commands and Permissions
These commands are based on permissions. The basic command can be performed by anyone. The others require special admin permissions.

**View Global Multiplier**

The command _/globalmultiplier_ or _/gmulti_ opens up the global multiplier GUI. Select the booster of your choice and continue in the specific booster menu.
Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. They will be active for **15 minutes** at a time!

```
Command: /globalmultiplier or /gmulti
Permission: None

Command: /gmultiplier <offline player> or /gmulti <offline player>
Permission: multiplier.admin
```

**Add Global Multiplier**

The command _/addglobalmultiplier or /addgmulti_ allows you to give a specific, online player a specific global multiplier. Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. The time needs to be entered in seconds

```
Command: /addglobalmultiplier <player> <money, exp or mobcoin> <multiplier> <seconds> or /addgmulti <player> <money, exp or mobcoin> <multiplier> <seconds>
Permission: multiplier.add

Example: /addgmulti Verwarmingman exp 2.75 100
Result: Verwarmingman received a 2.75x global exp multiplier for 1m40s
```

**Set Global Multiplier**

The command _/setglobalmultiplier or /setgmulti_ allows you to set a specific global multiplier for a specific, online player. Boosters have a mininimum multiplier of 1.25 and a maximum multiplier of 2.75. The time needs to be entered in seconds

```
Command: /setgmultiplier <player> <money, exp or mobcoin> <multiplier> <seconds> or /setgmulti <player> <money, exp or mobcoin> <multiplier> <seconds>
Permission: multiplier.set

Example: /setgmulti_ Verwarmingman exp 2.75 100
Result: Verwarmingman's 2.75x global exp multiplier time has been set to 1m40s
```