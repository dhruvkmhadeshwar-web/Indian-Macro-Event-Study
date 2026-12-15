# Indian-Macro-Event-Study
Event study of how 22 large-cap Indian stocks react to RBI policy days (63 events) and Union Budgets (16 events). Five tests, two factor models, placebo checks and a multiple-testing audit. Mostly a careful null result.
# Do Indian Stocks Flinch at the RBI? (And at the Budget?)

An event study of how large-cap Indian stocks react to **RBI Monetary Policy Committee announcements** and **Union Budget days**, tested with five statistical tests, two factor models, placebo simulations and a multiple-testing check.

![Placebo histogram](figures/placebo_histogram.png)

## TLDR

- **Direction: nothing.** Average 3-day abnormal returns around RBI days and Budget days are statistically indistinguishable from zero under every test and both models.
- **RBI days look priced in.** The Nifty 50 moved 0.69% on RBI days vs 0.69% on normal days (p = 0.984).
- **Budget days: a fragile hint of bigger moves.** Mean absolute abnormal return was 0.497% vs 0.346% for random placebo dates (empirical p = 0.030), but this does **not** survive a Bonferroni correction (cutoff 0.0125), and dropping any one of the five largest events pushes p above 0.05.

| Event | Model | N | Mean CAR[-1,+1] | t-test p |
|---|---|---|---|---|
| RBI (all) | One-factor | 63 | +0.06% | 0.259 |
| RBI (all) | Two-factor | 62 | +0.01% | 0.828 |
| Budget (all) | One-factor | 16 | -0.15% | 0.370 |
| Budget (all) | Two-factor | 15 | -0.09% | 0.551 |

## The question

If markets are efficient, public news should be priced in the instant it lands. An event study tests that: does a stock's return on announcement day differ from what its normal behaviour predicts?

## Method

1. **Events:** 63 RBI MPC announcements (Oct 2016 onward) and 16 Union Budgets (2014 to 2026), compiled by hand from official sources. Weekend Budget sessions missing from Yahoo Finance are mapped to the next trading day.
2. **Expected returns:** market model fitted on trading days -150 to -31 before each event.
   - *One-factor:* Nifty 50.
   - *Two-factor:* Nifty 50 + Nifty Next 50.
3. **Abnormal return (AR)** = actual return minus expected return. **CAR** = cumulative AR over a window (main window: days -1 to +1).
4. **Inference:** all stocks react on the same date, so ARs are averaged across stocks within each event first, then tested across events.
5. **Tests:** cross-event t-test, bootstrap (10,000 resamples), sign test, Wilcoxon signed-rank, and a simplified BMP test.
6. **Placebo:** 1,000 random sets of non-event dates, matched in count, to ask whether real event days are unusual in the *size* of reaction, not just direction.
7. **Multiple testing:** Bonferroni across the four unsigned placebo tests (cutoff 0.05 / 4 = 0.0125).
8. **Robustness:** leave-one-out on Budget events, a rate-sensitive sector spread (Banks + NBFC + Real Estate/Infra minus IT + FMCG + Pharma), and a re-run excluding weekend Budgets.

## Limitations

- **Small samples:** 16 Budgets, 3 of them interim, so interim-only tests are suppressed (N < 5). Effects smaller than roughly 0.5% are likely undetectable in subgroups.
- **Concentrated result:** the Budget magnitude finding depends on a few large days and fails Bonferroni.
- **Weekend sessions:** Yahoo Finance lacks bars for the special Saturday/Sunday Budget sessions of 2015, 2020 and 2026, so those events use the Monday-mapped window. Excluding them gives N = 13 and p = 0.010, shown as a robustness check, not the headline.
- **Data gaps:** the Nifty Next 50 series has no value for Saturday 1 Feb 2025, so the two-factor model drops that Budget and the RBI meeting of 7 Feb 2025.
- **No expectations data:** surprise is not measured directly (no poll or bond-yield surprise series).
- **Survivorship:** the 22 stocks are current large caps, not the historical index constituents.
- **Not investment advice.**

```

