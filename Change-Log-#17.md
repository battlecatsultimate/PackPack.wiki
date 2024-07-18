# Change Log #17

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2317-ko-KR) |

</div>

## Role System Change

As users might have noticed, the bot has been having strict role system over the time. The bot 
required users to allow it to have role manage permission because it had to create bot's own
*moderator* role which will allow moderators to use server managing commands

Of course, this temporarily created role could be removed after assigning proper moderator role to
the bot via `p!idset` command. But even then, the bot still required users to keep said moderator
role, otherwise it will create temporary moderator role back again. If moderators force the bot to
not have role manage permission, the bot didn't rather respond to any commands

This caused the conflicts among the users who couldn't trust the bot, worrying if the bot may cause
any troubles in their servers. What moderators may want was just feature of the bot showing stats of
units or enemies. So enforcing servers to have moderator roles, or to have role manage permission 
wasn't correct choice

Thus, now the bot won't require role manage permission anymore. It won't create any roles even if 
the permission was given to the bot as well. Bot will allow users to not assign any moderator role 
to the bot. This has become optional

Instead, bot will check if user has server manage permission, or administrator when user called 
server managing commands. If the server doesn't have any roles (which means that any users won't 
have server manage permission), bot will check if user is the owner of the server. If moderators 
have assigned the role via `p!idset`, then the bot will normally check if user has assigned role or
not, just like how it has been acting before

If anything that matches the condition couldn't be found, bot will deny the commands for all users.
Of course, this is limited only to server manage commands. Other normal commands will be able to be
called still

### p!idset

Due to this change, `p!idset` (Or `p!serverconfig`) command got affected. Now moderators can just
assign nothing to allow any users who have server manage permission to user moderator-only commands

---

<div align="center">

| <img src="./image/CL17/00.png"> |
|:-------------------------------:|
|   Changed `p!idset` commands    |

</div>

### Direct Message

The bot has capability to send direct message to inviters when they invited the bot to any server.
The bot asked users to allow role manage permission if the bot was invited with permission disabled
before, but now it doesn't say such thing. Instead, the bot only mentions that users can assign 
proper moderator role to the bot via `p!idset` command

Also, whenever the bot restarts, it checked if there are any servers where moderator role was 
*incorrectly* assigned. If any found, the bot will create temporary moderator role (Called
`PackPackMod`) again, and if the bot found that it lacked the permission, it will notify either 
inviter or owner again. This could cause annoyance to the users, and this notification was removed

## Server Locale Detection

<div align="center">

|      <img src="./image/CL17/01.png">       |
|:------------------------------------------:|
|      <img src="./image/CL17/02.png">       |
| Example of the bot detecting server locale |

</div>

If the server is community server, and has its own primary language set, the bot will detect that
and automatically change the language of the bot for that server. Of course, this can be changed via
`p!serverconfig` or `p!serverlocale` at any time

## Bug Fix

- Now the bot can set language of user/server properly without causing error
- The bot can display title of event data post properly
- The bot can assign additional message for event data post properly

---

<div align="center">

<[Next Change Log](./Change-Log-%2318-ko-KR) | [Previous Change Log](./Change-Log-%2316)>

</div>