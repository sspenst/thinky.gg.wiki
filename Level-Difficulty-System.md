Pathology has an automatic system to assign difficulties to levels based on the play time of users.

## [Difficulty Categories](https://github.com/sspenst/pathology/blob/main/components/difficultyDisplay.tsx)

|| Name | Threshold (s) |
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

Special cases:
- If less than 10 users have played a level, it will show `⏳ Pending` instead of a difficulty category.

