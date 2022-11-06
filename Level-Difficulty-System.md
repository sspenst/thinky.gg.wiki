Pathology has an automatic system to assign difficulties to levels based on user play time.

## [Difficulty Categories](https://github.com/sspenst/pathology/blob/main/components/difficultyDisplay.tsx)

|| Name | Threshold (sec) |
| - | - | - |
|🐥| Kindergarten | 1 |
|✏️| Elementary | 45 |
|📝| Junior High | 120 |
|📚| Highschool | 360 |
|🎓| Bachelors | 600 |
|💉| Masters | 1200 |
|🔬| PhD | 2400 |
|🧬| Professor | 4800 |
|📜| Grandmaster | 9600 |
|🧠| Super Grandmaster | 19200 |

## [Difficulty Estimate](https://github.com/sspenst/pathology/blob/main/helpers/getDifficultyEstimate.ts)

A level's difficulty estimate is calculated by dividing its total play time by its number of solves. The difficulty estimate is then compared against the above thresholds to find the difficulty category.

For example, if a level has 5 solves and a total play time of 3600 seconds, it would have a difficulty estimate of 3600 / 5 = 720, which would make the difficulty category `🎓 Bachelors`.

If less than 10 users have played a level, it will show `⏳ Pending` instead of a difficulty category.

## [Play Attempts](https://github.com/sspenst/pathology/blob/main/pages/api/play-attempt/index.ts)

While playing a level, requests are made every 30 seconds to track play time. If you complete a level and continue to play the same level, the extra play time is not included in the difficulty estimate calculation. However, this extra play time is still tracked to handle the case where a new record is set.

To account for inactivity: If you stop playing, play time stops being tracked.

To account for thinking periods: If you stop playing but start playing again within 15 minutes, it is counted as if you had played for the whole time while you were idle.

Note that the level author is not included in the difficulty estimate. A level must have at least one clear from a user other than the author in order to have a non-Pending difficulty. The only case where this is not true is if a new record is set, in which case the level author's play time after publishing would be included in the difficulty estimate calculation.