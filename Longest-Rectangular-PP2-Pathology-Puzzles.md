This wiki page documents the longest known PP2/Pathology puzzles which fit within small $M \times N$ rectangles.

To preview and play any of these levels, just copy the level data into the [Pathology Level Creator](https://pathology.thinky.gg/create)

In PP2/Pathology, all types of boxes are allowed and there can be holes.

|     | 2 |  3 |  4 |  5  |  6  |  7  |  8  |   9  |  10  |  11  |  12  |  13  |  14  |  15  |$\cdots$| N |
|:---:|:-:|:--:|:--:|:---:|:---:|:---:|:---:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:------:|:-:|
|**1**| 1 |  2 |  3 |   4 |   5 |   6 |   7 |   8  |   9  |  10  |  11  |  12  |  13  |  14  |        | $N - 1$ |
|**2**| 2 |  4 |  6 |  10 |  16 |  19 |  24 |  35  |  40  |  53  |  60  |  72  |  81  |  91  |        | $\Theta(N^2)$ |
|**3**|   | 10 | 16 |  32 |  49 |  83 |  94 | 126  | 140  |   ?  |   ?  |   ?  |   ?  |   ?  |        | $\geq N^2 + 3N - 17$ |
|**4**|   |    | 32 |  70 | 152 | 210 | 251 |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |        | ? |
|**5**|   |    |    | 149 | 240 | 308 |   ? |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |        | ? |
|**6**|   |    |    |     | 341 |   ? |   ? |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |        | ? |
|**7**|   |    |    |     |     | 570 |   ? |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |        | ? |
|**8**|   |    |    |     |     |     |1025 |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |   ?  |        | ? |

The 2x2-12, 3x3-7, and 4x4 have been confirmed optimal by exhaustive computer search.

## $2 \times N$
The longest $2 \times 2$ and $2 \times 3$ match the results for PP1.

The longest $2 \times 4$, 5, and 6, were found by LifereaperX by hand:
[LifereaperX's 2x4](https://pathology.thinky.gg/level/lifereaperx/2x4),
[LifereaperX's 2x5](https://pathology.thinky.gg/level/lifereaperx/2x5),
[LifereaperX's 2x6](https://pathology.thinky.gg/level/lifereaperx/2x6)

sspenst provides a general construction for an $2 \times N$ with $N > 5$ which is suboptimal but seemingly close to optimal:

### If $N = 0 \mod 3$ then we can achieve $\frac{N^2 + 2N}{3}$ steps

For $N = 6$ we have:
```
310000
552024
```
To scale this puzzle, insert $3 \times 2$ segments of the form:
```
000
520
```
Between the last hole and the first box, ex.
```
310000 -> 310000000 -> 310000000000
552024 -> 555202024 -> 555520202024
```

### If $N = 1 \mod 3$ then we can achieve $\frac{N^2 + 2N - 6}{3}$

For $N = 7$ we have:
```
3100000
5502024
```
The construction is similar to that of $N = 0 \mod 3$, but now there is a space between the boxes and the holes

### If $N = 2 \mod 3$ then we can achieve $\frac{N^2 + 2N - 14}{3}$

For $N = 8$ we have:
```
31020050
55042020
```
This construction is also similar.

## $2 \times 9$
Found by mathmasterzach by computer search
```
550856064
315600000
```

## $2 \times 10$
Found by mathmasterzach by computer search
```
3100560000
5508506064
```

## $2 \times 11$
Found by mathmasterzach by computer search
```
00800805513
48080056055
```

## $2 \times 12$
Found by mathmasterzach by computer search
```
550805600064
315500600600
```
 
## $2 \times 13$
Found by mathmasterzach by computer search
```
5508560000060
3155560060064
```

## $2 \times 14$
Found by davidspencer6174 and FlashBack by computer search
```
4I0002020555F3
00020B5H05A055
```

## $2 \times 15$
Found by FlashBack by computer search
```
550805000060064
315556060006000
```

## $3 \times 3$
[LifereaperX's 3x3 (by hand)](https://pathology.thinky.gg/level/lifereaperx/3x3)
```
060
370
140
```

## $3 \times 4$
[LifereaperX's 3x4 (by hand)](https://pathology.thinky.gg/level/lifereaperx/3x4)
```
0413
0210
0255
```

## $3 \times 5$
Created by hand by davidspencer6174 and mathmasterzach
```
08555
0BH29
04535
```

## $3 \times 6$
Found by davidspencer6174 via computer search
```
000085
0CBA01
004153
```

## $3 \times 7$
[mathmasterzach's Analog Watch (via computer search)](https://pathology.thinky.gg/level/mathmasterzach/analog-watch)
```
0000000
0H20HG0
0041035
```

## $3 \times 8$
[FlashBack's Insular Dwarfism (via computer search)](https://pathology.thinky.gg/level/flashback/insular-dwarfism)
```
35114000
0F0F2GG0
0H000000
```

## $3 \times 9$
[Reach's Blessed Veil (via computer search)](https://pathology.thinky.gg/level/mazewindu/3x9-126-blessed-veil)
```
000H0A535
0FHHF0FA0
00040C500
```

## $3 \times 10$
Found by davidspencer6174 via computer search
```
53510A50G5
4BC0FBF727
0000000000
```

## $4 \times 4$
[RisingStar111's 4x4 (by hand)](https://pathology.thinky.gg/level/risingstar111/4x4)
```
0600
5JD0
3A40
5080
```

## $4 \times 5$
[davidspencer6174's Beyond Measure (via computer search)](https://pathology.thinky.gg/level/davidspencer6174/beyond-measure)
```
52020
0F4E3
CG625
585B5
```

## $4 \times 6$
[davidspencer6174's Break Infinity (via computer search)](https://pathology.thinky.gg/level/davidspencer6174/break-infinity)
```
000000
0E0I90
0F2G35
000465
```

## $4 \times 7$
[mathmasterzach's Cassette Rewind (via computer search)](https://pathology.thinky.gg/level/mathmasterzach/cassette-rewind)
```
5084000
5132DF0
0BA2010
5500600
```

## $4 \times 8$
[Reach's and Risingstar111's Crystal in the Dusk (via computer search)](https://pathology.thinky.gg/level/mazewindu/4x8-251-crystal-in-the-dusk)
```
04100055
022D0060
0E0F70D5
000000B3
```

## $5 \times 5$
[davidspencer6174's Capital C (via computer search)](https://pathology.thinky.gg/level/davidspencer6174/capital-c)
```
53005
0EF21
0I400
0B820
00000
```

## $5 \times 6$
Variant of [davidspencer6174's Bigfoot (via computer search)](https://pathology.thinky.gg/level/davidspencer6174/bigfoot)
```
000E05
FE0060
5BE0I0
0J4025
536J50
```

## $5 \times 7$
[davidspencer6174's Barn's Broadside (via computer search)](https://pathology.thinky.gg/level/davidspencer6174/barns-broadside)
```
1000000
5082FA0
00C05I0
51112H0
5031400
```

## $6 \times 6$
[davidspencer6174's Giant Golden-Crowned Flying Fox (via computer search)](https://pathology.thinky.gg/level/davidspencer6174/giant-goldencrowned-flying-fox)
```
000011
022000
04F960
7A0350
017D50
000000
```

## $7 \times 7$
By davidspencer6174 (via computer search)
```
5000800
0EJA0G0
AE000H5
0012220
1004100
311115A
5555050
```

## $7 \times 8$
By mathmasterzach (via computer search)
```
11111001
11111001
00200000
021100G0
00042020
00111111
05555503
```

## $8 \times 8$
[Risingstar111's Reality (with computer aid](https://pathology.thinky.gg/level/risingstar111/reality)
```
10001000
10I00020
10101120
0010C560
091121G0
02560000
457510C1
15055535
```