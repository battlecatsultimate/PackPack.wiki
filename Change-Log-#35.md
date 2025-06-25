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

After clicking the button, bot will show you which embed type you want to adjust. Currently, there
are 3 embed types : Unit, Enemy, and Stage. Each embed types contains different display settings. In
the list of the embed type, each embed types contains commands that will be affected

<div align="center">

| ![Watch the video](./image/CL35/00.png)](https://raw.githubusercontent.com/wiki/battlecatsultimate/PackPack/image/CL35/00.mp4)  |
|:----------------------------------:|
| Example of adjusting embed setting |

</div>

Above video shows how to adjust embed display setting with example of unit stat embed. As you can 
see, the bot will show you example embed to you, so that you can easily figure out which config
adjusts which part of embed. 

#### Unit

<div align="center">

| <img src="./image/CL35/02.png"> |
|:-------------------------------:|
|     Unit embed setting menu     |

</div>

---

<div align="center">

<[Previous Change Log](./Change-Log-%2333)>

</div>