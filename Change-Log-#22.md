# Change Log #22

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2322-ko-KR) |

</div>

## Slash Command Rework

Slash command is good user-friendly feature in Discord. However, developing them is quite painful
procedures. So I left it abandoned for long time. For example, while all the message commands allows
users to use interactive UIs such as buttons or lists. However, equivalent ones for slash commands 
still required users to select reaction instead. Another major problem of slash command was not 
being able to query units, enemies, or stages. Users had to provide exact name of what they want to
search to make it work. I encountered one bug related with slash command, and while I'm at it, I 
decided to rework all these 3 slash commands, so that users can use them more conveniently

### `/fs` Command

<div align="center">

|       <img src="./image/CL22/00.png">        |
|:--------------------------------------------:|
| `/fs` command allowing users to search units |

</div>

It's easy to understand if you think that `p!fs` message command is now migrated into `/fs` slash 
command as well. Users can query any units with interactive UIs like the picture above. Also one 
good thing about slash command is auto-complete feature

<div align="center">

|    <img src="./image/CL22/01.png">     |
|:--------------------------------------:|
| Auto completion in `/fs` slash command |

</div>

Whenever user types the unit's name, PackPack will now suggest you possible name options. Once you
select it, after adjusting other parameters, bot will bring that unit directly to the users

### `/es` Command

<div align="center">

|    <img src="./image/CL22/02.png">     |
|:--------------------------------------:|
| Auto completion in `/es` slash command |

</div>

`/es` command is exactly same like `/fs`. Bot will allow users to search through enemies along with 
suggested name like the picture above. 

### `/si` Command

<div align="center">

|    <img src="./image/CL22/03.png" >    |
|:--------------------------------------:|
|    <img src="./image/CL22/04.png" >    |
| Auto completion in `/si` slash command |

</div>

`/si` command is little bit different from other two slash commands. This is because `/si` command
also allows users to filter stage by maps and map categories. But don't worry. Bot will suggest maps
and map categories properly for each parameter, and bot directly suggests filtered stages only to 
users when handling `name` parameter like the 1st picture above.

---

All these 3 slash commands reworks are in very early phase. So there can be critical bug that make
commands not work together. Also on the code side, now normal message command codes and slash 
command codes are mixed together, making them compatible each other. So normal message commands also
may have critical bugs as well. Once you found the problems, please notify the developer in
[support server](https://discord.gg/hnRBMpmrqW)

---

<div align="center">

<[Next Change Log](./Change-Log-%2323) | [Previous Change Log](./Change-Log-%2321)>

</div>