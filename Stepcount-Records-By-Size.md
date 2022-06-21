

# Maximum Stepcounts By Size

A bit of an interesting question is the largest number of steps that can be obtained for a given level size. Some records are presented here.


# PP1
Maximum known stepcounts:
|   | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8|
| ------------- | ------------- | ------------- |------------- |------------- |------------- |------------- |------------- |------------- |
| **1**  | N/A  | X | X | X | X | X | X | X |
| **2**  | 1  | 2 | X | X | X | X | X | X |
| **3**  | 2  | 4 | 8 | X | X | X | X | X |
| **4**  | 3  | 5 | 11 | 14 | X | X | X | X |
| **5**  | 4  | 7 | 14 | 18 | 22 | X | X | X |
| **6**  | 5  | 9 | 17 | 26 | 31 | ? | X | X |
| **7**  | 6  | 10 | 20 | ? | 36 | ? | ? | X |
| **8**  | 7  | 12 | 23 | ? | 44 | ? | ? | ? |
| **$n$**  | $n - 1$ | $\lfloor(\frac{3N}{2})\rfloor$ (when $N \geq 5$) | $3N-1$ (when $N \geq 3$) | ? | ? | ? | ? | ?

Constructions:
$1\times n$: Trivial

$2\times n$, $n<5$: Trivial

$2\times n$, $n >= 5$, $n$ odd: Zig-zag pattern

<img src="https://user-images.githubusercontent.com/15203494/174719715-e0de60c9-95c4-441d-bb33-c475b6a7f4f7.png" width="100" />

$2\times n$, $n >= 5$, $n$ even: Zig-zag pattern with a delaying block at the start

<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669550356754432/image8.png" width="100" />

$3\times n$, $n \geq 3$: Lock at the bottom with long path around

<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669550105079828/image7.png" width="150" />

$4\times 4$: Two very different solutions, found by Flashback and dgriff24 respectively.

<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669549417222174/image4.png" width="200" />
<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669549865996288/image6.png" width="200" />

$4\times 5$: Expanded version of dgriff24's $4 \times 4$

<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669549673082890/image5.png" width="200" />

$4\times 6$ by davidspencer6174:

<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669548515430410/image1.png" width="200" />

$5\times 5$ both by davidspencer6174: 

<img src="https://cdn.discordapp.com/attachments/660171120376283141/988669548897140766/image2.png" width="250" /> <img src="https://cdn.discordapp.com/attachments/660171120376283141/988669549152972851/image3.png" width="250" />

$5\times 6$ both by Hem:

<img src="https://cdn.discordapp.com/attachments/974136926200270850/988521988752539728/unknown.png" width="250" />
<img src="https://cdn.discordapp.com/attachments/974136926200270850/988522207259021332/unknown.png" width="250" />

$5\times 7$ by Hem:

<img src="https://cdn.discordapp.com/attachments/974136926200270850/988527851672322108/unknown.png" width="250" />

$5\times 8$ by Hem:

<img src="https://cdn.discordapp.com/attachments/974136926200270850/988527851894603836/unknown.png" width="250" />

# PP2/Pathology

Maximum known stepcounts:
|   | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| ------------- | ------------- | ------------- |------------- |------------- |------------- |------------- |------------- |
| **1**  | N/A  | X | X | X | X | X | X |
| **2**  | 1  | 2 | X | X | X | X | X |
| **3**  | 2  | 4 | 10 | X | X | X | X |
| **4**  | 3  | 6 | 16 | 30 | X | X | X |
| **5**  | 4  | 10 | 24 | 52 | 110 | X | X |
| **6**  | 5  | 16 | 34 | ? | ? | ? | X |
| **7**  | 6  | ? | ? | ? | ? | ? | ? |
| **$n$**  | $n - 1$ | ? | ? | ? | ? | ? | ?

Currently, all of these records except for the trivial $1 \times n$ can be found in [LifereaperX's levels](https://pathology.k2xl.com/world/625b337f5ea070bc09b75d76). LifereaperX attributes the $4 \times 4$ to ybbun and the $3 \times 5$ to salamander.

# Asymptotics
Asymptotically, I believe PP1 on an $n \times n$ grid is $\Omega(n^4)$. In the top half of the grid, one can create $\Theta(n^2)$ directional locks in alternating directions in the style of the level [Forgive Me](https://pathology.k2xl.com/level/raszlo/level-54-forgive-me?wid=61fe329e5d3a34bc11f62345). In the lower half of the grid, one can make a winding path of length $\Theta(n^2)$ that must be traversed once per directional lock.

The best I can do for PP2 is also $\Omega(n^4)$. Even a long hole level can just fit $\Theta(n^2)$ blocks which take $\Theta(n^2)$ moves per block to bring to their associated holes.

With the addition of fully general restricted movements in Pathology, I think there is some hope for an exponential construction, but I haven't been able to produce one myself. The fact that a constellation of left-right and up-down blocks could conceivably be reset to its original position opens up the possibility of a counting-in-binary sort of construction. (This could in theory have been attempted with PP1 blocks as the reusable component, but it seems like the player has too much freedom with PP1 blocks for this to work.)
