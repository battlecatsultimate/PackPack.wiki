Type : [Constraint Command](https://github.com/battlecatsultimate/PackPack/wiki/Commands#constraint-commands)<br>
Level : [Member](https://github.com/battlecatsultimate/PackPack/wiki/Commands#member)<br>
DM : Allowed

***

## Alias

`loc`

## Parameter

`Language [Required]` : Language to be set. Below are possible languages.

```md
0 = Auto
1 = English
2 = Traditional Chinese [中文]
3 = Korean [한국어]
4 = Japanese [日本語]
5 = French [Français]
6 = Italian [Italiano]
7 = Spanish [Español]
8 = German [Deutsch]
9 = Thai [ภาษาไทย]
```
- Example : `p!locale 0`, `p!locale 2`

## Description

This bot has multilingual feature, it can support several languages (Though not all languages are fully translated. Some of them are partially translated, or only names are translated).

<div align="center">

| <img src="https://user-images.githubusercontent.com/49793724/225819290-976157af-68a6-49c5-8f13-2a9b480c555a.png"> |
| :---: |
| Example of changing language to Japanese |

</div>

For `Auto` language setting, this means that you are following server's language preference. For example, if server have set language to Japanese, then texts will be shown as Japanese to you as well (as long as texts are translated).

<div align="center">

https://user-images.githubusercontent.com/49793724/225821799-bdf07697-7e23-4c5d-a61e-a50646049d5d.mp4


Explanation of `Auto` language setting

</div>

Above example video shows that when you call `p!loc 0` (`loc` is alias of `p!locale`), it shows texts in English first. But when user changed server's language preference to Korean via `p!sc` command, you can see that texts got changed to Korean when you call same `p!loc 0` command.

Another tip is that you can change language also via [p!config](https://github.com/battlecatsultimate/PackPack/wiki/p!config) command.