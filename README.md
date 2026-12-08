# PvPoke.com to Poracle
A simple repo that convert the [rankings of PvPoke.com](https://pvpoke.com/rankings/) to [Poracle](https://github.com/KartulUdus/PoracleJS) commands or Pokémon aliases. 
All of those commands/aliases are updated automatically on the CI.

## Pokemon aliases
Add those aliases to the file `config/pokemonAlias.json`. 

<!-- aliases-start -->
```json
{
  "top30Little": [
    690, 580, 753, 710, 590, 592, 751, 688, 607, 318, 345, 72, 422, 194, 597,
    406, 86, 339, 810, 152, 653, 170, 564, 37, 546, 667, 43, 540, 283
  ],
  "top30Great": [
    809, 778, 845, 195, 36, 334, 428, 671, 222, 980, 823, 288, 105, 959, 799,
    593, 748, 812, 618, 22, 38, 752, 395, 206, 197, 184, 737, 101, 160, 302,
    386, 687
  ],
  "top30Ultra": [
    959, 823, 36, 718, 671, 640, 778, 89, 160, 487, 395, 537, 799, 146, 911,
    593, 143, 181, 845, 812, 809, 38, 477, 131, 157, 365, 977, 488, 663, 895,
    379, 658, 205, 260, 386, 765, 867, 733, 110
  ],
  "top30Master": [
    484, 888, 646, 376, 382, 718, 483, 643, 249, 792, 901, 800, 716, 889, 890,
    250, 645, 802, 647, 644, 383, 809, 671, 791, 445, 905, 730, 717, 812, 648,
    1000, 381, 983, 487, 130, 464
  ]
}
```
<!-- aliases-end -->

After restarting Poracle, you can easily track those Pokémon like this:
```shell
!track top30Little little1
!track top30Great great1
!track top30Ultra ultra1
```

## Commands
Poracle is able to process track commands in bulk, so you can easily copy and paste those commands to track every Pokémon. 
Also, since legendaries are not always available in the wild, they aren't counted when making the top 30, but still added to the list just in case.

### Rank 1 of the top 30 Pokémon in little league ranking
<!-- top30little-start -->
```
!track little1 690 580 753 710 590 592 751 688 607 318 345 72 422 194 597 406 86 339 810 152 653 170 564 37 546 667 43 540 283
```
<!-- top30little-end -->

### Rank 1 of the top 30 Pokémon in great league ranking
<!-- top30great-start -->
```
!track great1 809 778 845 195 36 334 428 671 222 980 823 288 105 959 799 593 748 812 618 22 38 752 395 206 197 184 737 101 160 302 386 687
```
<!-- top30great-end -->

### Rank 1 of the top 30 Pokémon in ultra league ranking
<!-- top30ultra-start -->
```
!track ultra1 959 823 36 718 671 640 778 89 160 487 395 537 799 146 911 593 143 181 845 812 809 38 477 131 157 365 977 488 663 895 379 658 205 260 386 765 867 733 110
```
<!-- top30ultra-end -->
