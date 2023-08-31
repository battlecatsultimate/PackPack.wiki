# Change Log #5

<div align="right">

| 🌐 Language |
| :---: |  
| [🇰🇷 한국어](./Change-Log-%235-ko-KR) |

</div>

## More Thai Support

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141556818519277578/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                       Stage information in Thai                                     |

</div>

Stage names in Thai weren't supported before because Ponos didn't upload translations in their server. They uploaded full translation data in their server recently, so bot can show stage name in Thai from now on. Also there was problem that thai letters in image were displayed as boxes. This problem has fixed as well.

## DPS Graph

Based on [Surge Theory](https://docs.google.com/document/d/1qhYUwA5SoFtMAcMgpyvmvZxtCnWqlsjsYcj2kuS5L8k/edit#heading=h.3zab35rxfcah), bot can draw DPS graph depending on each range, with consideration of surge and wave.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141558075967414373/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                          DPS graph example                                          |

</div>

As you can see, not only unit/enemy's base attack, but also bot considered surge's dps as well, so users can see on which range would make target receive more or less damage. Graph itself has high resolution like below too

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141558020518719488/graph.png" width=50%> |
| :-----------------------------------------------------------------------------------------------------------: |
|                                                      Graph image                                              |     

</div>

### `p!formdps` Command

For unit, users can view DPS graph by calling `p!formdps` command. Since this graph is only about attack, it doesn't have that many kinds of parameters. You can apply level and talent just like `p!formstat` command, but special thing about this command is considering treasure.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141560932682711090/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                 DPS graph with considering treasure                                 |

</div>

Since unit has special abilities such as `Strong Against`, `Massive Damage`, or those abilities which give increase to damage, DPS may vary depending on targets. For this, bot has capability to show both normal DPS graph, and DPS graph with consideration of treasure. With this way, users can compare how strong specified unit can be for proper targets, and rest of them.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141561945284161556/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                Unit stat embed with DPS graph button                                |

</div>

Other than calling `p!formdps` command, users can access DPS graph via button in unit's stat embed. Click `DPS Graph` button, and users can easily access DPS graph of said unit.

### `p!enemydps` Command

For enemies, users can access DPS graph by calling command `p!enemydps`. This command only has one type of parameter : Magnification, parameter being `-m`. Again, since DPS graph is only about damage, users has to pass only one value when modifying magnification. 

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141563330239143936/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                          Enemy's DPS graph                                          |

</div>

Just like unit, users can also access DPS graph via enemy stat embed like below

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/966783925068374027/1141563814400249896/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                 DPS graph button in enemy stat embed                                |

</div>

## Bug Fix

- Fixed bug where Master of the Pacific unit had incorrect targeting when talents are applied
- Fixed bug where Thai letters weren't rendered properly in any images (i.e. `p!stageinfo`)
- Fixed problem that bot takes talent level value only up to 5 types of talents (bot didn't consider super talent)
- Fixed bug that bot didn't show effective value for damage in compacted mode

---

<div align="center">

<[Next Change Log](./Change-Log-%236) | [Previous Change Log](./Change-Log-%234)>

</div>