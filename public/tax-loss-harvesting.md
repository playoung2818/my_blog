# Is There Still Tax-Loss Selling Pressure in December?

Every December, investors can sell stocks that lost money during the year. The loss lowers their tax bill. This is called **tax-loss harvesting**. If enough investors sell the same losing stocks at the same time, those stocks should fall further in December and bounce back in early January, when the selling stops.

Older research found this pattern. I wanted to know whether it still shows up in stock prices from 2010 to 2025.

**Short answer: no.** I could not find a consistent December drop or January rebound.

![Losers vs. winners in December and January, 2010–2025](/images/tax-loss-harvesting.png)

## How I tested it

I used daily prices for 1,088 stocks that are in the S&P 500 or the S&P 600 today. The S&P 600 adds smaller companies, where the effect should be strongest.

For each year from 2010 to 2025:

1. At the end of November, I ranked every stock by its return since January 1.
2. The bottom 10% are the **losers**. The top 10% are the **winners**. I left out stocks under $5.
3. I compared both groups with the average stock in two windows:
   - **December 1–21**, when tax-loss selling should push losers down;
   - **December 22 to January 15**, when losers should bounce back.

Comparing with the average stock removes the effect of the whole market going up or down.

I also ran two checks:

- **The same test in every month.** If December is special, it should stand out from the other eleven months.
- **Trading volume.** If investors dump losers in December, losers should trade more heavily than usual.

## What I found

| Test | If tax-loss selling mattered | What happened |
| --- | --- | --- |
| Losers minus winners, Dec 1–21 | Losers fall behind | Losers were **0.76 points ahead** on average. They fell behind in only 8 of 16 years. |
| Losers minus winners, Dec 22–Jan 15 | Losers rebound | Losers were 0.90 points ahead. The result is not statistically significant. |
| Losers vs. the average stock, Dec 22–Jan 15 | A rebound | +1.25 points. This is the strongest result, but it is still not significant. |
| The same test in every month | December stands out | December looks like any other month. |
| Smaller companies (S&P 600) | The effect is strongest | +1.01 points. Not significant. |
| December trading volume | Losers trade heavily | Losers and winners trade the same way. |

The volume chart has one large spike in mid-December. That spike is options expiration and index rebalancing, which affect losers and winners equally. Volume then falls during the holidays.

Some years match the classic pattern. In 2015, 2020, and 2022, losers fell in December and rebounded in January. Other years show the opposite, so the average is close to zero.

## Why older research found the opposite

I found three reasons.

**Selling is not the same as a price drop.** [Ivković, Poterba, and Weisbenner (2005)](https://www.aeaweb.org/articles?id=10.1257/000282805775014461) show that individual investors do sell losing stocks for tax reasons, mostly in December. But selling only moves prices if nobody steps in to buy. Today, many traders expect this selling. They buy the cheap losers in December and sell them in January. This absorbs the selling pressure.

**The studies cover different years.** [Poterba and Weisbenner (2001)](https://scottweisbenner.web.illinois.edu/RESEARCH/PAPERS/JF_JanuaryEffect_Feb2001_353-368.pdf) used changes in tax rules in earlier decades to show that tax-loss selling contributed to turn-of-year returns. Since then, the pattern has become well known. Automated tax-loss harvesting also sells losers throughout the year, not only in December.

**The studies cover different stocks.** The classic effect was strongest in small, thinly traded stocks. My sample is mostly large and mid-sized companies, where a few tax sellers are a small part of daily trading.

## What this means

Tax-loss selling is real. But among large and mid-sized US stocks from 2010 to 2025, it does not leave a reliable mark on prices.

This matches a broader idea: **beta is easy, alpha is hard.** Beta is the return you get from owning the market, and an index fund gives it to you almost for free. Alpha is the return above that. A well-known pattern like this one attracts traders, and their trading removes the extra return.

## Limitations

- **Survivorship bias.** I used companies that are in the indexes today. Companies that collapsed and left the indexes are missing. This makes losers look better than they were, and it could hide some selling pressure.
- **No very small stocks.** The effect was strongest in micro caps, which this sample leaves out.
- **Sixteen years is a short sample.** The 95% confidence range for the December result runs from about −1.1 to +2.6 percentage points. A small effect of about one point could still exist.

A fairer test would use the whole market, including companies that no longer trade, for example from CRSP.

The code, data list, and full results are [on GitHub](https://github.com/playoung2818/tax-loss-harvesting).
