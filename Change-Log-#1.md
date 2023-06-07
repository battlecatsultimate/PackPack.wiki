# Change Log #1

<div align="right">

| 🌐 Language |
| :---: |  
| [🇰🇷 한국어](./Change-Log-%231-ko-KR) |

</div>

## 12.3 Language Data

Now bot will be able to search BC data with global 12.3 version's names.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109828884649754654/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                     Unit stat with 12.3 data                                        |

</div>

## `p!idset` Command Rework

Until now, `p!idset` required moderators to pass several arguments such as `-me`, `-m`, etc. to assign role data into the bot. Since some of commands require users to have specific roles to work, moderators need to assign proper roles to the bot. This doesn't mean that bot will touch Discord's roles or channels, it's just that moderators tell the bot which role it should recognize as `Moderator`, `Member`, etc.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109830424764612639/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                          Improved `p!idset` command                                 |

</div>

However, due to command's complexity, most of moderators didn't know how to use this command, and they just used `PackPackMod` role, which is created by the bot as a temporary `Moderator` role (Basically, moderators need to assign said role to themselves to use bot's moderator-only command). To solve problem, I made the command more straight-forward, and easier to use by using Discord components feature.

 - [Moderator](https://github.com/battlecatsultimate/PackPack/wiki/Commands#moderator) Role

Moderator role allows users to use moderator-only commands such as `p!idset` itself, or any other commands. At first, since the bot can't figure out which role is moderator role in the server, it creates `PackPackMod` role as temporary moderator role (This is why bot requires `Role Manage` permission when being invited to the server). Since moderator would have permission to manage the roles, they will be able to assign temporarily created role to themselves. This is important because if moderators don't assign said role to themselves, they won't be able to call moderator-only commands, or especially `p!idset` command.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109831589027926166/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                    Moderator role selection                                         |

</div>

Moderators must select only one role, and this select menu can't be empty because there must be assigned moderator role, or bot won't work properly (If moderators remove assigned role itself via Discord, bot will create `PackPackMod` role again). This way, they can assign proper and real moderator role to the bot.

 - [Member](https://github.com/battlecatsultimate/PackPack/wiki/Commands#member) role

Member role is another role-level used by a lot of commands such as `p!formstat`, and so on. Moderators really don't need to assign member roles to the bot because it will recognize everyone in the server as member except bot. But if moderators don't want to allow everyone to use this bot's commands, they can assign member role to the bot

 - Booster role

Booster role is server booster's role. It doesn't really need to be server's booster role, and it can be any roles technically. You can unregister assigned booster role by selecting nothing in the list. This will be used for commands such as `p!boosteremoji`, `p!boosterrole`, `p!boosterpin`, etc.

 - Custom role

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109836777830748260/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                      Custom role managing page                                      |

</div>

Moderators may want to assign any other role into the bot for limiting the channels, etc. In this case, they can create their own custom role in the bot. Click `Click to assign custom role` button to create custom role, and modal panel will appear. 

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109837122342490202/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                    Custom role assignment modal                                     |

</div>

You can type name and role ID (numeric one). Due to Discord's lack of support for modal, I couldn't put role select menu into the modal, so moderators need to copy role's ID manually. This is planned to be improved once Discord supports more fluent modal.

<div align="center">

https://github.com/battlecatsultimate/PackPack/assets/49793724/703a5cab-ba7e-47de-a9cd-1e5cfee020c8

Creating custom role

</div>

Once moderators provide name of custom role (Name doesn't need to be same with role's name), and ID, the bot will check data thoroughly and assign custom role to itself. 

<div align="center">

https://github.com/battlecatsultimate/PackPack/assets/49793724/dabbc9eb-7d5f-48d8-91d6-8bcf5769d18d

Custom role removal

</div>

If moderators want to unregister assigned custom role from the bot, they can use select menu below. Due to limit of Discord's select menu, custom role can be created only up to 25.

## `p!boosterpin` Command

In the case when moderators want to allow boosters to pin/unpin messages, they need to give `Message Manage` permission to boosters. However, this permission also allows not only pin/unpin, but also removal of messages which can be abused easily. To solve such problem, I added command that checks whether this user is booster or not, and pin/unpin message for them. Also, bot has capability to allow pin/unpin only in specific channels (up to 25 channels). Also moderators need to assign booster role via `p!idset` command to make this command work. **`p!bp` is alias of this command.**

### Configuring booster pin permission

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109846974204739725/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                       Booster pin allow config                                      | 

</div>

Moderators can allow boosters to pin/unpin message via `p!serverconfig` command. Once it's turned on, boosters can use pin/unpin message permission in any channels. To make them able to pin/unpin messages only in limited channels, moderators have to select channels in select menu below

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109846850174984272/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                          Limiting channels                                          |

</div>

Once channel is selected, boosters will be able to use this command only in designated channels.

### For boosters

Once moderators allowed boosters to pin/unpin messages, they can pin/unpin messages in several way. If message is pinned already, the bot will unpin it instead, and vice versa.

 - ID

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109850923880153220/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                       Pinning message via ID                                        |

</div>

Boosters can pass message ID to specify the message that they want to pin/unpin. Of course, message must be in the same channel where boosters call the command.

 - Message Link

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109851923424747632/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                   Pinning message via message link                                  |

</div>

Of course, most users wouldn't have turned on developer mode in Discord, so they may not be able to copy raw and numeric message ID. In this case, they can copy message link to specify message.

 - Reply

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1109852998311608411/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                      Pinning message via reply                                      |

</div>

Or, just replying to message can reduce the tediousness. Boosters don't need to pass any data in this case because reply itself is data for the bot.

---

<div align="center">

<[Next Change Log](./Change-Log-%232) | [Previous Change Log](./Change-Log-%230)>

</div>