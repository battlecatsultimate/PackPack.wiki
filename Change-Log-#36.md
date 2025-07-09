# Change Log #36

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2336-ko-KR) |

</div>

## Asset Cache System

Bot has been offering rich information to users with visualized media. However, whenever bot offers 
such media to users, bot needs to render required things with GPU. Surely, this doesn't take long 
time to finish, but still it gives loads to hosting server nonetheless. Also, sending rendered media
to Discord takes up internet traffic too

Considering bot has reached 5k servers, and yet its size is still growing, to reduce workload of
hosting server as much as possible, I have implemented asset cache system. Instead of rendering 
media whenever user calls the command, bot will cache rendered media in Discord channel and use 
attachment link instead

This can raise few worries among the users. It's also true that there can be bug related with new
cache system as it's in very early phase, and it hasn't been fully tested. But I tried my best to 
minimize such potential problems, so you won't need to worry too much

### Data Change

Ponos has been releasing updates every month, and some of old data, such as unit stat, stage enemy 
scheme, animation data, etc. also gets modified due to balance of the game, or bug fix. If bot 
starts to cache data, bot may send outdated data to users. This shouldn't be worried because I made
bot analyze internal values and generated has code based on them. Hash code is good for checking
whether internal data has been changed or not. If data gets changed, hash code will be different, so
bot will re-generate updated media automatically

<div align="center">

| <img src="./image/CL36/00.png"> |
|:-------------------------------:|
|    Asset cache with has code    |

</div>

As you can see the picture above, cache that can be changed in the future will contain its own hash
code (In this picture `083A3` is hash code)

### Access of the Cache

You can access cached assets in [PackPack Support Discord Server](https://discord.gg/hnRBMpmrqW).
If you have found problem or outdated asset cache, please join the server and report them to 
developer of the bot

### Advantage

Thanks to this system, bot will need to render any media only once until data change happens. This
means that bot will be able to re-load same data much faster than before. I will explain below, but
this allowed me to implement several new QoL features that are expected to be really helpful to the
users

## Stat Embed Switch

Continuing from asset cache system, as mentioned in advantage section, bot now has capability to 
allow users to switch units' forms, stages, and so on

### Unit

<div align="center">

https://github.com/user-attachments/assets/7b7d97ae-bdfd-4b17-9ce0-d120e9e87331

Example of unit embed switching

</div>

Unit stat command (`p!fs`) now allows users to switch forms freely

<div align="center">

| <img src="./image/CL36/01.png"> |
|:-------------------------------:|
|   DPS graph with back button    |

</div>

Also, users can go back to stat embed after viewing talent info or DPS graph. There can be slight 
delay if there's any media that hasn't been cached yet, but once rendering is done, response would 
get faster

### Enemy

<div align="center">

https://github.com/user-attachments/assets/b2b8ed59-7be4-4e75-ad16-65ed1d9b756b

Example of enemy embed switching

| <img src="./image/CL36/02.png"> |
|:-------------------------------:|
|   DPS graph with back button    |

</div>

Since enemy doesn't have any forms to be switched, there's not much change to enemy stat command
(`p!es`). However, just like unit stat embed, users can go back to enemy stat embed after viewing
DPS graph of it

### Stage

<div align="center">

https://github.com/user-attachments/assets/43b92468-9709-4fde-bf19-79523dcb2622

Example of stage embed switching

| <img src="./image/CL36/03.png"> |
|:-------------------------------:|
|  Stage switch button and menu   |

</div>

Stage stat command (`p!si`) also got one big feature : Stage switching. Users can view other stages
in the same map. Also to reduce tediousness, there will be stage select menu which allows 
you to switch up to 4 next stages, or 5 previous stages

Keep in mind that clicking other buttons like Background button will remove all the buttons because
these buttons use rendering process, and can't be cached because these media type requires bot to
cache for very niche situation (Media won't be likely reused, thus there's no point to cache them)

## Bug Fix

<div align="center">

| <img src="./image/CL36/04.png"> |
|:-------------------------------:|
|   Incorrectly drawn DPS graph   |

</div>

- Fixed problem where DPS graph is drawn incorrectly
- Fixed `p!si` not accepting compact parameter (`-c`, or `-compact`)

---

<div align="center">

<[Next Change Log](./Change-Log-%2337) | [Previous Change Log](./Change-Log-%2335)>

</div>