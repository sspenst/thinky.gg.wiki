Pathology has 10 level difficulty categories.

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

## Level Difficulty Estimate

A level's difficulty estimate is calculated by dividing the total play time by the number of solves. The difficulty estimate is then compared against the above thresholds to find the difficulty category.