# Change Log #21

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2321-ko-KR) |

</div>

## 13.7 Data

<div align="center">

| <img src="./image/CL21/00.png"> |
|:-------------------------------:|
|     13.7 unit data example      |

</div>

Now bot supports 13.7 data

For now, only unit names and enemy names are translated into temporary names. **Keep in mind that these translated names aren't official, and they can be changed to correct official name in the future.**

---

### Unit Name
#### New UF
- 158 `毘沙門軍神・上杉謙信` -> **Phantasmal Kenshin**
    - It's unclear that new UF for Kenshin will get this name or not despite considering wargod's naming format. But it's better than choosing this way instead of direct translation
#### New TF
- 111 `野跳ねる白猫ノノCC` -> **White Cat Nono CC**
    - Actual translation is `Exciting White Cat Nono CC`, but just went with `White Cat Nono CC`
- 303 `ネコ給食当番` -> **School Lunch Cat**
    - This is related with culture in East Asia in the school. Basically, school provides lunch to students, and students distributes foods to other students in each class. Every week or day, each students get turn to distribute the food, and this is what `給食当番` means. Since America or other area don't have culture like this, so I just went with `School Lunch Cat`
- 568 `イディ:NX` -> **Idi: NX**
- 649 `絶影の忍神・服部半蔵` -> **Immortal Hanzo**
- 683 `吸血鬼公爵・真田幸村` -> **Vampire Duke Yukimura**
#### New Units
- 768 `たいてんき` | `たいてんきCC` -> **Taitenki** | **Taitenki CC**
- 769 `花咲かじいさん` | `暴食怪樹オオザクラ` -> **Hanasaka Jiisan** | **Monster Tree Oozakura**
    - `花咲かじいさん` is based on folklore in Japan called [Hanasaka Jiisan](https://en.wikipedia.org/wiki/Hanasaka_Jiisan). Considering ultra soul's first forms' names directly reference to name of the folklores, I went with `Hanasaka Jiisan`
    - This is bad translation. `暴食` means `Overeating`, `怪樹` means `Monstrous Tree`. `オオザクラ` means `Big Cherry Blossom`. Just like its appearance, it's `Overeating Monster Tree Big Cherry Blossom`. But using the term `Big Cherry Blossom` is weird, so I borrowed Japanese pronunciation directly as `Oozakura`
- 770 **Oozakura Spirit**
- 771 `生命の賢者Dr.ノーヴァ` | `生命の賢者ネコノーヴァ` -> **Sage of Life Dr. Nova** | **Sage of Life Nova Cat**
- 772 `パンプキンソドム` | `ソドム・オー・ランタン` -> **Pumpkin Sodom** | **Sodom O' Lantern**
    - `パンプキン` is katakana word meaning `Pumpkin`, `ソドム` means `Sodom`
- 773 `スモウ・ザ・ミイラ` | `マミー・ザ・ハロウィン` -> **Sumo The Mummy** | **Mummy The Halloween**
### Enemy Name
- 698 `ダ・チョー老` -> **Z. Ost**
    - This can't be translated. In the part of `ダ・チョ`, `ダチョウ` means `Ostrich`. `チョー` alone means `Super`. `老` means `Old`, combining these two, it  becomes `Elder`. In summary, it's pun using two words of Ostrich and Elder, also putting • in the middle, making it also sound like `Da Elder`, but this name is pun of Japanese, so it can't be translated into good name other than `Z. Ost`, following BCEN's naming format
- 699 `生命の賢者Dr.ノーヴァ` -> **Sage of Life Dr. Nova**
- 700 `イディ:Ne` -> **Idi: Ne**
- 701 `ネコ給食当番` -> **School Lunch Cat**

---

## Blast Attack in DPS Graph

<div align="center">

| <img src="./image/CL21/01.png"> |
|:-------------------------------:|
|   DPS graph with blast attack   |

</div>

Since 13.7, new ability called `Blast Attack` has been added. This ability, of course, will affect units' or enemies'
actual DPS, so bot will consider this ability as well

<div align="center">

<[Next Change Log](./Change-Log-%2322) | [Previous Change Log](./Change-Log-%2320)>

</div>