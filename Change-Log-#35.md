# Change Log #35

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2335-ko-KR) |

</div>

## Advanced Embed Setting

### Removal of Extra Information Flag

Bot has been offering extra information to users if they used the parameter of `-e` or `-extra` in 
various command such as `p!fs` or `p!si`, and so on. However, some extra information was unwanted by
many users, rather taking up the place in embeds. To solve the problem, I have implemented advanced
embed setting. Basically this setting will allow users to selectively see few extra information 
only. Due to this change, I have removed extra flag parameter from commands as this became 
redundant

### Accessing the Setting

<div align="center">

|       <img src="./image/CL35/00.png">      |
|:------------------------------------------:|
| Advanced embed config button in `p!config` |

</div>

Users can access advanced embed setting via `p!config` command

<div align="center">

| <img src="./image/CL35/01.png"> |
|:-------------------------------:|
|    Embed type selection menu    |

</div>

After clicking the button, bot will aks you to choose which embed type you want to adjust. 
Currently, there are 3 embed types : Unit, Enemy, and Stage. Each embed types contains different 
display settings. In the list of embed type, you can see which commands will be affected

<div align="center">

https://github.com/user-attachments/assets/010c948d-61a7-4273-b51a-ae32c5792543

Example of adjusting embed setting

</div>

Above video shows how to adjust embed display setting with example of unit stat embed. As you can 
see, the bot will show you example embed to you, so that you can easily figure out which config
adjusts which part of embed

#### Unit

<div align="center">

| <img src="./image/CL35/04.png"> |
|:-------------------------------:|
|     Unit embed setting menu     |

</div>

Unit embed has 3 extra information sections : Unit Description, Evolve Description, and Evolve Cost
Image. Other stats are considered to be crucial for figuring out what this unit is, so users can't
adjust display setting of rests of the embed

#### Enemy

<div align="center">

| <img src="./image/CL35/02.png"> |
|:-------------------------------:|
|    Enemy embed setting menu     |

</div>

Currently enemy stat embed contains only 1 extra information, enemy description. Users can toggle
it off to see stats of enemy only

#### Stage

<div align="center">

| <img src="./image/CL35/03.png"> |
|:-------------------------------:|
|    Stage embed setting menu     |

</div>

Stage embed has 4 extra information : Miscellaneous Information, Extra Stage Information, Material
Drop Information, and Reward/Score Drop Information. Every extra information can technically be 
useful to users. But embed still can get lengthy depending on situation, so I separated them
individually

### Server Config

<div align="center">

| <img src="./image/CL35/05.png">  |
|:--------------------------------:|
| Advanced embed setting in `p!sc` |

</div>

Since each server also can have its own config, `p!sc` also got advanced embed setting button.
Moderators can access this feature in `Command Setting` section

For users or servers who have turned on `Extra Info` flag in `p!config`/`p!sc`, since `-e` or
`-extra` flag has been removed, this config has been removed together. Instead, all display settings
in advanced embed setting will be turned on to keep the effects of `Extra Info` config. Users and
servers still can adjust display setting dynamically

---

<div align="center">

<[Next Change Log](./Change-Log-%2336) | [Previous Change Log](./Change-Log-%2334)>

</div>