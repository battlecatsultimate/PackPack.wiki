# Change Log #31

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2331-ko-KR) |

</div>

## Slash Command Permission Rework

Until now, there was no proper permission structure for slash commands. This caused the problem because
users could use slash commands without any problems even if moderators disallowed users from using
message commands. To solve this problem, I reworked the permission structure of slash commands

<div align="center">

|    <img src="./image/CL31/00.png">    |
|:-------------------------------------:|
| Bot denying due to channel permission |

</div>

If moderator decided to disallow users from using bot commands in specific channel, and if users try to
use slash commands in said channel, bot will deny users from using the commands like the picture above

<div align="center">

| <img src="./image/CL31/01.png"> |
|:-------------------------------:|
| Bot denying due to commands ban |

</div>

Same for command ban. If user is banned from using any commands in the server, user trying to use slash
commands will be notified with denial message

## New Event Data Flag

Ponos has added new event data flag called `5-Capsules`. This allows users to roll 5 times with 500 cat
foods. Ponos enabled this to gacha by putting specific flag into event data. Now bot has capability to
detect this flag like the picture below

<div align="center">

| <img src="./image/CL31/02.png"> |
|:-------------------------------:|
| Bot detecting `5-Capsules` flag |

</div>

Gacha with `5-Capsules` flag will be flagged with code of `5`

## New Version Detection Channel Separation

As mentioned in [Change Log #25](./Change-Log-%2325), there was potential problem that new version
detection feature could be activated only by also activating event data post feature. This problem has
been resolved, and moderators shall separate two features individually. Now moderators can make bot post
either event data only, or new version detection post only, or simply, both.

<div align="center">

|    <img src="./image/CL31/03.png">    |
|:-------------------------------------:|
| Reworked event data subscribe section |

</div>

Moderators still need to call `p!se` command to use new version detection feature. However, like the
picture above, moderators can assign channel for event data post and new version detection post separately

---

<div align="center">

<[Next Change Log](./Change-Log-%2331) | [Previous Change Log](./Change-Log-%2330)>

</div>