# Change Log #14

<div align="right">

|             🌐 Language              |
|:------------------------------------:|  
| [🇰🇷 한국어](./Change-Log-%2314-ko-KR) |

</div>

## Locale Command Reworks

<div align="center">

| <img src="./image/CL14/00.png"> |
|:-------------------------------:|
| Example of reworked `p!locale`  |

</div>

The problem of locale-related commands was that they weren't user-friendly. Users had to offer number 
which can't be figured out which number indicates which language. To fix this problem, I implemented 
Discord UI component which users can easily see which languages are existing, and what current language
 is set as. Thus you won't need to pass any number anymore

<div align="center">

| <img src="./image/CL14/01.png"> |
|:-------------------------------:|
|  Example of reworked `p!sloc`   |

</div>

This also applies to `p!serverlocale` command. You can easily swap your server's locale easily via 
reworked command.

## Russian Support

<div align="center">

| <img src="./image/CL14/02.png"> |
|:-------------------------------:|
|      PackPack with Russian      |

</div>

Thanks to users, bot now has capability to show text in Russian. Of course, BC itself doesn't support
 Russian, so official names will be displayed in English still, but rests of texts are all translated 
into Russian.

### Credit

- [babuin_riga](https://github.com/BabuinRiga)
- tensytyan
- terakopik93 (лл#6691)
- unknownentity0968 (UnknownEntity#0968)

Above user list is users who translated to Russian. They will be credited in main page of this github.
 Thanks for translating the bot

---

<div align="center">

<[Next Change Log](./Change-Log-%2315) | [Previous Change Log](./Change-Log-%2313)>

</div>