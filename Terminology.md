# Introduction

Since there are so many confusing ways to refer to the same thing in the Riichi Mahjong game, there is potential for confusion in both code and API of the game engine. This document lists all canonical terms used in the game engine, as well as their equivalent terms (in curly braces), shorthands, and internal representations (in inline code blocks) when applicable.

The main policy for choosing canonical term:
*   Prefer original Japanese term (from Wikipedia) written in full Romaji
*   Allow convenience shorthands as long as they do not cause ambiguity

# General

* Pai {牌, hai, tile}


## Pai

Standard Hierarchy:
*   Shuupai {数牌, suupai, numerals, suites} : `/[0-9][mps]/`
    *   Wanzu {萬子, manzu, characters} : `/[0-9]m/`
    *   Pinzu {筒子, cookies, dots, circles} : `/[0-9]p/`
    *   Souzu {索子, bamboos, bars} : `/[0-9]s/` 
*   Tsuupai {字牌, jihai, honors} : `/[1-7]z|[ESWNBGReswnbgr]/`
    *   Fonpai {風牌, kazehai, winds} : `/[1-4z]|[ESWNeswn]/`
        *   Chanfonpai {圏/荘/場風牌, bakazehai, prevailing/round wind}
        *   Menfonpai {門/自風牌, jikazehai, seat wind}
    *   Sangenpai {三元牌, dragons} : `/[5-7]z|[BGRbgr]/`
        *   Haku {白板, shiro, white, blue} : `/5z|[Bb]/`
        *   Hatsu {緑發, green} : `/6z|[Gg]/`
        *   

Note:
*   For winds, `/[1-4]z/` is the canonical internal representation, while ESWN (1=east, 2=south, 3=west, 4=north; in this order) are the corresponding meanings and 
*   

Other important concepts:
*   



*   Raotoupai {routouhai} : `/[19][mps]/`
*   Yaochupai


# References

https://ja.wikipedia.org/wiki/麻雀牌
https://en.wikipedia.org/wiki/Mahjong_tiles