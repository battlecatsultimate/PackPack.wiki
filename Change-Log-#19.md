# Change Log #19

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2319-ko-KR) |

</div>

## 13.6 Data

<div align="center">

| <img src="./image/CL19/00.png"> |
|:-------------------------------:|
|     13.6 unit data example      |

</div>

For now, only unit names and enemy names are translated into temporary names. **Keep in mind that these translated names aren't official, and they can be changed to correct official name in the future.**

---

### Unit Name
#### New Ultra Form
- 397 `天誅Z・風隼さくら` -> **[Untranslated]**
    - This can't be translated as it has too different name formatting from BCEN
#### New True Form
- 471 `ブラックライスト` -> **Black Heracrist**
    - Actual translation is `Blacrist`, connecting `Bla"ck"` and `"cr"ist`. But I just separated it
- 472 `デカネロン` -> **Great Nero**
    - `デカ` usually means `Big`, or `Large`. I don't know the lore behind of this character, but unit explanation indicates that character got more powerful, and that's all. So I just used noun `Great`
- 527 `ネコゼリーまんじゅう` -> **Jelly Manju Cat**
    - Manju is traditional Japanese food according to [wiki](https://en.wikipedia.org/wiki/Manj%C5%AB), and its actual name is Mizu Manju, meaning `Water Manju`, but for some reason, Ponos picked `Jelly Manju` instead. I think it's to connect with other forms, but it's only guess after all
- 655 `氷結の精霊王ブリザレーナ` -> **Blizalina**
    - It can be translated `Blizarena` alternatively. Direct translation is `Frost Element Queen Blizarena`
#### New Units
- 762 `天空神スーパーゼウス` | `ギガント全能神スーパーゼウス` -> **God of the Sky Super Zeus** | **Almighty Super Zeus**
    - For first form, in the word `天空神`, `天` means `Sky`, `空` means `Sky/Upper Space`, `神` means `God`, so combining each makes `God of the Sky`
    - For second form, `ギガント` means `Gigant`. And in the word `全能神`, `全` means `All`, `能` means `Ability`, so `全能` means `(Good at) All Abilities`. It makes translation weird if I translate the name as `Gigant Almighty God Super Zeus`, so referencing from original zeus, I picked `Almighty Super Zeus`
- 763 `ネコダイナザウルス` | `メカ・ネコダイナザウルス` -> **Dinosaur Cat** | **Mecha Dinosaur Cat**
- 764 **Dinosaur Cat Spirit**
- 765 `古びたタマゴ:N206` | `赤いタマゴ:N206` | `ネコホタテ` -> **Ancient Egg: N206** | **Cinnabar Egg: N206** | **Scallop Cat**
- 766 `イワシ` | `イワシCC` -> **Sardine** | **Sardine CC**
- 767 `イカ` | `イカCC` -> **Squid** | **Squid CC**
### Enemy Name
- 695 `丸太` -> **Log**
- 696 `大岩` -> **Giant Rock**
- 697 `ツバサターン` -> **Satan Brollow**
    - `ツバ` means `Swallow` (The bird referencing of Brollow), and `サターン` is `Satan`. So it just means `Swallow Satan`. No pun that I can find of. So I just picked `Satan Brollow`

---

## Help Command Rework
### Paging System
Help command ([p!help](./p!help)) has been offering rich information to the users. However, there 
was a problem that users didn't notice how to see explanation of each command (Despite the 
description being in the embed). So I just added page system into main help command itself

<div align="center">

| <img src="./image/CL19/01.png"> |
|:-------------------------------:|
|  Example of command categories  |

</div>

Users will have to select category first to see each group of commands. This is because listing all
the commands into one chunk will rather make users tedious to find the command that users want to
look into

<div align="center">

| <img src="./image/CL19/02.png"> |
|:-------------------------------:|
|        List of commands         |

</div>

Once the category is selected, the bot will display each command's simple description. Users can go 
back and forth to see more commands. These commands are sorted alphabetically, so it won't be hard 
to locate or find the commands. For the case when the users want to see the details of specific 
command, users can select command in the menu. The users also can go back to select other categories
as well

<div align="center">

| <img src="./image/CL19/03.png"> |
|:-------------------------------:|
|      Command showing usage      |

</div>

Also, before selecting the command, the bot will show simple representative usage of each command

<div align="center">

| <img src="./image/CL19/04.png"> |
|:-------------------------------:|
|   Explanation of the command    |

</div>

After selecting the command, the bot will now show the detailed explanation of the command, 
providing rich information of it as much as possible. This doesn't mean users will have to access 
the command with this way. You can still access the explanation of the command directly by calling 
`p!help formstat` like before

### Alias Tag

<div align="center">

| <img src="./image/CL19/05.png"> |
|:-------------------------------:|
|            Alias tag            |

</div>

Each command has their own aliases. If you call the command with aliases, bot will perform that 
command exactly same. However, this information can be accessed only from `p!help` command. These
alias data was written in the description section. Problem of this was that sometimes mention of 
alias was in the middle of explanation of the commands, so many users couldn't notice this 
information. To improve, I separated alias tag completely, putting it upper than description 
section, making it easier to be found

<div align="center">

<[Next Change Log](./Change-Log-%2320) | [Previous Change Log](./Change-Log-%2318)>

</div>