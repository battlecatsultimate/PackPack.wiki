# Change Log #32

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2332-ko-KR) |

</div>

## Prefix Ban Feature

This bot allows users to assign their own custom prefix, so that users can make the bot recognize them
without using its default prefix (`p!`). However, since there are a lot of bots in Discord platform, 
sometimes users' custom prefix and other bot's prefix can be same. And with coincidence, if PackPack
and other bot shares same command name, users calling this command will make two bots triggered at the
same time. Also, if users try to abuse this, this can be led to serious spamming problem. Users also
can assign other bot's prefix as custom prefix in purpose too

<div align="center">

|    <img src="./image/CL32/00.png">    |
|:-------------------------------------:|
| Changed permission setting in `p!sc`  |

</div>

You can ban prefix in `p!sc` command, permission setting section. There will be new `Manage Disallowed
Prefix` button

<div align="center">

|  <img src="./image/CL32/01.png">   |
|:----------------------------------:|
| Disallowed prefix managing section |

</div>

Here, by clicking `Click Here To Disallow Prefix` to assign prefix that will be disallowed. Keep in
mind that bot will assign prefix with lowercase. This is because bot allows users to call the command
with capitalized prefix. If you want to disable custom prefix as whole for your server, simply click
`Disallow All Custom Prefix`. This won't clear assigned prefix list

<div align="center">

|         <img src="./image/CL32/02.png">          |
|:------------------------------------------------:|
| Notification with specifically disallowed prefix |

</div>

If user tried to use assigned disallowed prefix, user will get notified via bot like the picture above

<div align="center">

|   <img src="./image/CL32/03.png">   |
|:-----------------------------------:|
| Notification with custom prefix ban |

</div>

Same for the case when moderators decided to ban whole custom prefix in the server

---

<div align="center">

<[Next Change Log](./Change-Log-%2333) | [Previous Change Log](./Change-Log-%2331)>

</div>