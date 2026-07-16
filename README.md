# Kalshi vs. Options — Index Year‑End Range Markets

Interactive dashboard comparing Kalshi index range contracts (NDX / SPX year‑end
"close price range" markets) against the **option‑implied probability** for the
same strike bucket.

**Live site:** https://mschnei89.github.io/Kalshi-vs-Options-Index/

## What it shows
For each contract (settlement date + strike bucket) the chart overlays two daily
time series on a 0–100% probability axis:

- **Kalshi close probability** — the market's implied probability of settling in the bucket.
- **Option‑implied probability** — the same bucket probability derived from the index
  call chain at the *nearest listed option expiry*.

A shaded band highlights the **date mismatch**: the nearest option expiry does not
fall on the Kalshi settlement date (typically ~11–13 days earlier).

## Method
Option‑implied bucket probability comes from the risk‑neutral CDF

```
F(K) = clip(1 + ∂C/∂K, 0, 1)          (undiscounted)
P(K1 < S < K2) = F(K2) − F(K1)
```

estimated from call prices and isotonic‑smoothed (calls are convex/decreasing in
strike) to suppress single‑day noise. Bucket probabilities sum to ~1 across each
event by construction.

Open `index.html` locally or visit the live site.
