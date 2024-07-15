# Change Log #16

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2316-ko-KR) |

</div>

## Server Command Rework

I noticed that server managing commands weren't quite user-friendly, and were very confusing. They 
required complicated arguments, making moderators confused whenever using these commands. For 
example, calling `p!channelpermission` command requires you to pass what mod you are selecting, what
role you want to adjust, and which channels you want to add/remove as raw texts

Another problem was `p!serverconfig`. Despite the name of the command, it had similar layout with 
[`p!config`](./p!config), but just with additional server's own config. It didn't contain full 
server managing tools

To solve these problems, I reworked whole server management commands. Now every server managing 
commands are merged into `p!serverconfig`, and `p!serverconfig` got its own new layout with 
user-friendly UI interactions

---

<div align="center">

| <img src="./image/CL16/00.png"> |
|:-------------------------------:|
|  New `p!serverconfig` command   |

</div>

Now `p!serverconfig` has several categories for better organizations, and moderators can easily
go into subsections of each category. To reduce confusion as much as possible, I wrote what each
thing does as detailed as possible with small guides

---

### General Preferences

<div align="center">

| <img src="./image/CL16/01.png"> |
|:-------------------------------:|
|   General Preferences section   |

</div>

General preferences are very basic configs which will affect how bot will act in general situation

#### Role Assignment

Bot has strict relationship with roles. It's crucial part for making bot recognize members or not.
For example, if you assigned `role A` to the bot, member who doesn't have this role may not be able
to use the commands. Also, you can register custom roles into the bot which will be used for 
performing restricting users from using commands only in designated channels

---

### Command Setting

<div align="center">

| <img src="./image/CL16/02.png"> |
|:-------------------------------:|
|     Command setting example     |

</div>

This section will affect preferences or default value for some commands for your server. Keep in 
mind that these configurations are override by each member's preference. For example, even if you
have set default level as `50`, if user has their own preference with default level of `30`, then
bot will `30` as default level for that user only

Though for some preferences which may cause problem in the server, moderators will be able to force
users to follow server's preference instead

---

### Permission Setting

<div align="center">

| <img src="./image/CL16/03.png"> |
|:-------------------------------:|
|   Permission setting example    |

</div>

Permission setting will control users using the bot. For example, you can ban user from using this
bot in your server to prevent them from abusing the commands or spamming them

#### Channel Permission

Channel permission is the permission about the channels where users can use the commands. This 
permission is connected with registered role. For example, if you don't want members to use commands
in any channels, you can force members to use commands only in specific channels

---

### Channel Setting

<div align="center">

| <img src="./image/CL16/04.png"> |
|:-------------------------------:|
|     Channel setting example     |

</div>

Channel setting will allow you to use features which require assigning channels from moderators

#### Booster Pin

Booster pin feature is to solve problem allowing users to pin. The problem is that users would need
to have message manage permission to pin or unpin. Message manage permission also allows users to
delete message, it may bring huge problem at any time. Moderators can allow boosters to call the 
command which makes bot pin/unpin the messages, solving the problem

---

## Changes to Existing Server Managing Commands

After reworks of `p!serverconfig`, since I finished merging them into one command, I removed some
server managing commands which aren't used frequently. Below lists are change log for each affected 
command

### Removed Commands

- `p!addstatuschannel`, `p!removestatuschannel`

&emsp;&emsp;Merged into `p!serverconfig`, channel setting section

- `p!announcemessage`

&emsp;&emsp;Merged into `p!serverconfig`, channel setting section

- `p!allowchnnelpermission`, `p!ignorechannelpermission`

&emsp;&emsp;Merged into `p!servereconfig`, permission setting section

- `p!commandban`, `p!commandunban`

&emsp;&emsp;Merged into `p!serverconfig`, permission setting section

### Changed Commands

- `p!idset`
  - This command now directly connects to `p!serverconfig`, role registration manager in 
general preferences section
- `p!channelpermission`
  - This command now directly connects to `p!serverconfig`, channel permission manager in
 permission setting
  - Now bot doesn't require any arguments to be passed
- `p!subscribeevent`
  - This command now directly connects to `p!serverconfig`, event data post manager in 
channel setting
  - Not bot doesn't require any arguments to be passed

## Russian Ability Description

| <img src="./image/CL16/05.png"> |
|:-------------------------------:|
| Ability description in Russian  |

Mentioned in [Change Log #14](./Change-Log-%2314), bot has fully translated texts in Russian, but
ability descriptions weren't translated because it requires dynamic explanation, having different
structure from raw texts. Thanks to translators, Russian ability description is added as test

This means that some ability descriptions may have grammatical errors, or they may need more 
polishing. If you found any problem, feel free to join 
[support server](https://discord.gg/hnRBMpmrqW), and report the problem

---

<div align="center">

<[Next Change Log](./Change-Log-&2317) | [Previous Change Log](./Change-Log-%2315)>

</div>