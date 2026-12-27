# Are football betting odds accurate?

I wanted to know if something a bookmaker rates at 30% actually
happens about 30% of the time.

## What I did
- Took Bet365 odds and results from football-data.co.uk
- Turned the odds into probabilities and removed the bookmaker's margin
- Grouped them into five bands and compared predicted with actual
- Ran 10,000 simulations to see if the gaps could just be luck

## What I found
Overall the odds were very accurate.

In the 60-80% band (2016/17 to 2025/26), neither league showed
a clear bias:
- Premier League: 734 happened, 719 expected (p = 0.33)
- League Two: 197 happened, 189 expected (p = 0.34)

The interesting bit was Premier League favourites rated over 80%.
They won more often than expected:
- 2016/17 to 2025/26: 169 vs 158 (p = 0.04)
- 2006/07 to 2015/16: 83 vs 77 (p = 0.14)

## Am I sure?
No. I picked that band because it stood out, so the first p-value
flatters it. When I tested older seasons the gap was still there,
but it could easily have been luck.

## Limitations
- I removed the margin evenly across home, draw and away. Bookmakers
  may not add it evenly, which could explain some of the gap
- Only one bookmaker
- Not many matches have a favourite over 80%

## Next
Try other leagues, and other ways of removing the margin.

![Predicted vs actual](chart.png)