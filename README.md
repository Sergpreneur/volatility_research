# BTC Implied Volatility Surface (Deribit)

**Task.** Build and visualize the BTC options implied-volatility surface
from live market data — smile per expiry, ATM term structure, and skew term structure.

**Method.**
- Pull the active BTC option chain from the Deribit public API (live snapshot).
- Compute log-moneyness `k = ln(K/F)` and implied vol from quoted prices.
- Clean quotes (drop illiquid / zero-bid / wide-spread points).
- Fit the smile per expiry; build ATM vol term structure and skew term structure.

**Data.** Deribit public API, BTC options snapshot (Feb 2026).
~208 cleaned points across the three nearest expiries (13/20/27 Feb 2026).

**Output / takeaway.** A reproducible, descriptive view of the BTC vol surface:
per-expiry smiles, ATM term structure, and skew dynamics.
This is a market-microstructure / surface-construction study, not a trading strategy —
a single snapshot pulled directly from the venue.
