# polymarket

Looks up prediction market data on Polymarket through its public, read-only APIs: search, current prices as probabilities, order books, price history and recent trades. It needs no account or key and cannot place trades.

## Example prompts

- "What are the odds on Polymarket that the Fed cuts rates at its next meeting?"
- "Show me the ten highest-volume Polymarket events right now."
- "Pull the order book and the price history for the Yes side of that market."

## Example output

```text
$ python3 scripts/polymarket.py search "fed rate cut"
Found 14 results for "fed rate cut":

=== Fed decision in January? ===
  Volume: $48.3M  |  slug: fed-decision-in-january
  Will the Fed cut rates by 25 bps in January?
    Yes: 21.5% / No: 78.5%  |  Volume: $19.6M
    slug: fed-cuts-25-bps-january
  Will the Fed hold rates in January?
    Yes: 76.0% / No: 24.0%  |  Volume: $22.1M
    slug: fed-holds-rates-january
  Will the Fed cut rates by 50+ bps in January?
    Yes: 1.2% / No: 98.8%  |  Volume: $6.6M
    slug: fed-cuts-50-bps-january
```

```text
The market puts a 25 bps cut in January at about 21.5%, with a hold at 76.0%.

"Will the Fed cut rates by 25 bps in January?": 21.5% Yes ($19.6M volume)
"Will the Fed hold rates in January?": 76.0% Yes ($22.1M volume)

Want the order book or the price history for either one?
```

*Illustrative sample, not a recorded run.*

Market names, prices and volumes above are invented to show the format.
