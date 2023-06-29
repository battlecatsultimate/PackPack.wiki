# Change Log #2

<div align="right">

| 🌐 Language |
| :---: |  
| [🇰🇷 한국어](./Change-Log-%232-ko-KR) |

</div>

## 12.4 Data

Now bot will be able to search 12.4 BC data. This includes new unit/enemy/stages, and currently enemy-only ability, counter surge along with several other new data.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1115834097105903696/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                        12.4 unit data example                                       |

</div>

For now, only unit names and enemy names are translated into temporary names. **Keep in mind that these translated names aren't official, and they can be changed to correct official name in the future.**

---

### Translated Name

#### Unit Name

##### New TF

- 123 `ヴァルヴァルにゃんこ`  ->   **Armor Cats**
  - This is because unit explanation says it's goddess' armor. Direct translation is `Valval Cat`, and `Val` should come from `Valkyrie`, but since EN just goes with simple name such as `Bean Cat`, I decided to use `Armor Cats`.
- 409 `再会のちびレイ`  ->  **Reunion Ayanami**
  - I used translator for this part, but I can't find good adjective for `再会`, it means `Meet again`, `Reunite`, etc. For now name will be `Reunion Ayanami` thus.
- 413 `決意のエヴァ初号機＆ネコ`  ->  **Determined Eva Unit-01 & Cat**
- 488 `神殺しの船NNNネコヴンダー`  ->  **Godslayer Ship NNN Wunder**
  - In the word `神殺`, `神` means `God`, and `殺` means `Death`, or `Murder/Kill`, so yeah, Godslayer.
- 621 `にゃんこ研究家`  ->  **Cat Researcher**
  - `にゃんこ` is normally mentioned as `Cat` in EN.
- 633 `大妖怪結社チュンチュン` -> `Chunchun Busters`
  - Direct translation is `Great Yokai Busters Chunchun`. However, considering EN's naming, `Chunchun Busters` sounded better.

##### New Units

- 709 `隻眼の少女アスカ` | `碧眼の魔女アスカ`  ->  **One-eyed Girl Asuka** | **Blue-eyed Witch Asuka**
- 710 `エヴァ第１３号機` | `エヴァ第１３号機＆ネコ`  ->  **Eva Unit-13** | **Eva Unit-13 & Cat**
- 711 `バララガの誓い` | `オヨメノパサラン`  ->  **Vow of Balaluga** | **Oyomeno Pasalan**
  - Used direct translation for `Oyomeno Pasalan` due to failure to get proper reference.
- 712 `カオルガ` | `カオランパサラン`  ->  **Kaoluga** | **Kaolan Pasalan**
  - `Kao` means `Face` in Japanese.
- 713 `古びたタマゴ:N203` | `紫のタマゴ:N203` | `ネコピエロ`  ->  **Ancient Egg: N203** | **Violet Egg: N203** | **Cat Pierrot**

#### Enemy Name

- 647  ->  **Eva Unit-13**
- 648  ->  **Pierrot Castle**
- 649 `聖天ゴクラッコ`  ->  **Holy Angel Otter**
  - In word `聖天`, `聖` means `Holy`, and `天` means `Sky`, but usually `Angel` is mentioned as `天史`. We can assume that `天` is some sort of shortened word of `Angel`.
  - `ラッコ` is `Otter`. `ゴク` is `国` I assume. This is because if we then write `天国`, it means `Heaven`. It's weird to put `Heaven` into the name, so I just went with `Angel`.
- 650 `超暴獣イビルージョン`  ->  **Great Violent Beast Evirujohn**
  - In the word `超暴獣`, `超` means `Great`, or `Super`, `暴` means `Violent`, `獣` means `Beast`
  - ... `イビル` could be interpreted as `Bullying`, and `ジョン` is just `John`. I tried to merge `Evil` and `John`, but with weird distortion, so it became `Evirujohn`.
- 651  ->  **Shinji Castle**
  - This is just Shinji sitting on chair in train station. However, for simplicity, I just decided to pick `Shinji Castle`.

---

## Help Command Markdown

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1115835779483189278/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                                Help command's argument display before                               |

</div>

Until now, bot showed command's argument (parameter) information like above. This could be still fine, but texts looked too compacted, and it ruined readability a bit. Since Discord now supports more markdown formats, bot will show argument information like below.

<div align="center">

| <img src="https://cdn.discordapp.com/attachments/642008685199228946/1115836514564325438/image.png"> |
| :-------------------------------------------------------------------------------------------------: |
|                            New way of displaying argument using markdown                            |

</div>

## Bug Fixes

- Fixed bot not being able to catch new event data due to game's structure change.
- Fixed alias command listing aliases with weird markdown formats.

---

<div align="center">

<[Next Change Log](./Change-Log-%233) | [Previous Change Log](./Change-Log-%231)>

</div>