# Cleaning Log

**Prepared by:** Noor Fatin Aqilah binti Amat Roslan

| # | Problem | What we did | Affected | Reason | Notebook 02 |
|---|---|---|---|---|---|
| 1 | Broken row with rating 19 | Removed the row | 1 row | The values are in the wrong columns | Part 1 |
| 2 | Exact duplicate rows | Removed the rows | 483 rows | They give no new information | Part 2 |
| 3 | Same app listed again | Kept the row with the most reviews | 698 rows removed | It is probably the newest row | Part 2 |
| 4 | Numbers saved as text | Changed to numbers | 4 columns | We need numbers to calculate | Parts 2 and 3 |
| 5 | Size "Varies with device" | Set as missing | 1,228 apps | These apps have no fixed size | Part 3 |
| 6 | Missing Type | Filled as Free | 1 app | Its price is 0 | Part 4 |
| 7 | Missing ratings | Kept, but not used when we study ratings | 1,463 apps | We do not know the real rating | Part 6 |
| 8 | Very high Installs and Reviews | Kept | 1,981 and 1,659 apps | Very popular apps are real | Part 7 |
| 9 | Price $100 or more | Kept | 20 apps | The prices look real | Part 7 |

**Before cleaning:** 10,841 rows

**After cleaning:** 9,659 apps
