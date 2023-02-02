# Longest Pathology Puzzles By Size

This wiki page documents the longest known PP1 and PP2 puzzles which fit within small $M \times N$ rectangles.

Outside of trivial cases, these numbers should be considered lower bounds for the longest possible puzzles of various sizes.

To preview and play any of these levels, just copy the level data into the [Pathology Level Creator](https://pathology.gg/create)

## PP1
In PP1, all boxes can be pushed from all sides and there are no holes.

We have the following results for small PP1 puzzles:
|     | 2 | 3 |  4 |  5 |  6 |  7 |  8 |$\cdots$| N |
|:---:|:-:|:-:|:--:|:--:|:--:|:--:|:--:|:------:|:-:|
|**1**| 1 | 2 |  3 |  4 |  5 |  6 |  7 |        | $N - 1$ |
|**2**| 2 | 4 |  5 |  7 |  9 | 10 | 12 |        | $\lfloor(\frac{3N}{2})\rfloor$ |
|**3**|   | 8 | 11 | 14 | 17 | 20 | 23 |        | $3N - 1$ |
|**4**|   |   | 14 | 18 | 26 | 30 | 34 |        | ? |
|**5**|   |   |    | 22 | 31 | 36 | 44 |        | ? |
|**6**|   |   |    |    |  ? |  ? |  ? |        | ? |
|**7**|   |   |    |    |    |  ? |  ? |        | ? |
|**8**|   |   |    |    |    |    |  ? |        | ? |
<!--|$\vdots$||    |    |    |    |    |    |        |   |
|**N**|   |   |    |    |    |    |    |        | $\Omega(N^4)$ |-->

### $1 \times N$
Trivial construction of the form: `40...03`

### $2 \times 2$
```
40
03
```

### $2 \times 3$
```
413
000
```

### $2 \times 4$
```
4113
0000
```

### $2 \times N$
For odd $N \geq 5$, the optimal is a zig-zag pattern.
```
41000
00013
```
For even $N > 5$, the optimal is a zig-zag pattern with a delaying block at the start.
```
041000
020003
```

### $3 \times N$
A lock with a long handle.
```
00...020
41...123
00...020
```

### $4 \times 4$
Two very different solutions, found by Flashback and dgriff24 respectively.
```
0410
0232
0220
0200
```
```
0314
2200
0020
2020
```

### $4 \times 5$
Expanded version of dgriff24's $4 \times 4$.
```
11130
00422
01200
00201
```

3 More designs by davidspencer6174
```
00010
41023
01120
00020
```

```
00410
00232
02220
00200
```

```
02010
42023
00120
10020
```

### $4 \times 6$
By davidspencer6174.
```
000130
010422
011200
000201
```

### $4 \times 7$
Expanded version of davidspencer6174's $4 \times 6$
```
0000130
0110422
0111200
0000201
```

### $4 \times 8$
Expanded version of davidspencer6174's $4 \times 6$
```
00000130
01110422
01111200
00000201
```

### $5 \times 5$
Two very different solutions, both by davidspencer6174.
```
02010
02000
00222
41320
10200
```
```
30001
11100
00422
01200
00201
```

### $5 \times 6$
Two similar solutions, both by Hem.
```
131000
001010
224022
002100
102001
```
```
131000
001010
224010
002110
102000
```

### $5 \times 7$
By Hem.
```
1031000
0011010
2240022
0021100
1020001
```

### $5 \times 8$
By Hem.
```
13100201
00101200
22000422
00211100
10200001
```

## PP2/Pathology

We have the following results for small PP2 puzzles:
|     | 2 |  3 |  4 |  5  |  6  |  7  |  8 |$\cdots$| N |
|:---:|:-:|:--:|:--:|:---:|:---:|:---:|:---:|:------:|:-:|
|**1**| 1 |  2 |  3 |   4 |   5 |   6 |   7 |        | $N - 1$ |
|**2**| 2 |  4 |  6 |  10 |  16 |   ? |   ? |        | ? |
|**3**|   | 10 | 16 |  32 |  46 |   ? |   ? |        | ? |
|**4**|   |    | 30 |  55 |  98 | 110 |   ? |        | ? |
|**5**|   |    |    | 110 |   ? |   ? |   ? |        | ? |
|**6**|   |    |    |     | 151 |   ? |   ? |        | ? |
|**7**|   |    |    |     |     | 160 | 240 |        | ? |
|**8**|   |    |    |     |     |     |   ? |        | ? |


### $2 \times 4$
[LifereaperX's 2x4](https://pathology.gg/level/lifereaperx/2x4)
```
0041
0253
```

### $2 \times 5$
[LifereaperX's 2x5](https://pathology.gg/level/lifereaperx/2x5)
```
00013
00245
```

### $2 \times 6$
[LifereaperX's 2x6](https://pathology.gg/level/lifereaperx/2x6)
```
000013
420255
```

### $3 \times 3$
[LifereaperX's 3x3](https://pathology.gg/level/lifereaperx/3x3)
```
060
370
140
```

### $3 \times 4$
[LifereaperX's 3x4](https://pathology.gg/level/lifereaperx/3x4)
```
0413
0210
0255
```

### $3 \times 5$
By davidspencer6174 and mathmasterzach.
```
08555
0BH29
04535
```

### $3 \times 6$
By davidspencer6174 and mathmasterzach.
```
008555
01BH29
004535
```

### $4 \times 4$
[LifereaperX's 4x4](https://pathology.gg/level/lifereaperx/4x4) (attributed to ybbun).
```
5520
0020
11A0
3540
```

### $4 \times 5$
hi19hi19's improvement of [mathmasterzach's improvement](https://pathology.gg/level/mathmasterzach/4x5-54) of [LifereaperX's 4x5](https://pathology.gg/level/lifereaperx/4x5)
```
00013
0J415
02C60
00855
```

### $4 \times 6$
sspenst's starting position for part of [kjs0722's R1](https://pathology.gg/level/kjs0722/r1)
```
000000
49I220
53B000
580080
```

### $4 \times 7$
sspenst's modification of [mathmasterzach's 4x7-106](https://pathology.gg/level/mathmasterzach/4x7-106)
```
0000565
0EC0735
00C0H75
1460585
```

### $5 \times 5$
[LifereaperX's 5x5](https://pathology.gg/level/lifereaperx/5x5)
```
00025
02955
02515
0BB15
00413
```

### $6 \times 6$
[davidspencer6174's Generic](https://pathology.gg/level/davidspencer6174/generic)
```
000050
022055
00D015
40B015
0BB215
000013
```

### $7 \times 7$
[davidspencer6174's Escalator](https://pathology.gg/level/davidspencer6174/escalator)
```
3555555
1111155
00004D0
00B0BD0
02B2B00
02020D0
0000000
```

### $7 \times 8$
[Reach's Pathological Simplicity](https://pathology.gg/level/reach/pathological-simplicity)
```
55001111
31000011
11011224
10010010
10EE0010
10010000
11000111
```

## Asymptotics
The best known asymptotic growth for PP1 levels on an $n \times n$ grid is $\Omega(n^4)$. In the top half of the grid, one can create $\Theta(n^2)$ directional locks in alternating directions in the style of the level [Forgive Me](https://pathology.gg/level/raszlo/level-54-forgive-me?wid=61fe329e5d3a34bc11f62345). In the lower half of the grid, one can make a winding path of length $\Theta(n^2)$ that must be traversed once per directional lock.

The best known asymptotic growth for PP2 levels is exponential. One exponential construction is known: a modified version of Sokoban's exponential Fibo construction showcased by qqwref in [Fibo](https://pathology.gg/level/qqwref/fibo).