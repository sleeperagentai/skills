# flight-search

Finds the cheapest direct flights for a route and date by building pre-filled search links for Google Flights, Skyscanner and Kiwi.com, then working through them in a browser. It expects consent walls and CAPTCHAs, and switches site or hands over to you when one blocks automation.

## Example prompts

- "Find the cheapest direct flight from London Heathrow to Toronto on 3 July 2026, budget under £400, and give me links I can book from."
- "Look for nonstop flights from AMS to LIS on 14 March and set up a price alert if nothing is under 120 euros."
- "Skyscanner keeps showing me a robot check. Search BCN to JFK for 2 May on another site instead."

## Example output

```
Search links (open in a private window, then filter Stops to Nonstop and sort by price):

- Google Flights: https://www.google.com/travel/flights?q=flights%20from%20LHR%20to%20YYZ%20on%202026-07-03
- Skyscanner:     https://www.skyscanner.net/transport/flights/LHR/YYZ/2026-07-03/
- Kiwi.com:       https://www.kiwi.com/en/search/results/LHR/YYZ/2026-07-03/

What happened when I tried them:
- Google Flights showed the "Before you continue" consent page. After "Reject all" the results loaded.
- Skyscanner returned a "press and hold" robot check, so I moved on.
- Kiwi.com loaded results with the Non-stop toggle on.

Cheapest nonstop LHR to YYZ on 3 July, prices in GBP including taxes:
1. Air Transat, 11:05 to 14:00, £386 (Kiwi.com)
2. Air Canada, 12:10 to 15:05, £412 (Google Flights)
3. British Airways, 17:15 to 20:10, £455 (Google Flights)

Only the first is under your £400 budget. Fares move quickly, so book soon if it suits.
To watch for a drop instead, turn on "Track prices" on the Google Flights link.
Nearby alternative if prices rise: Hamilton (YHM).
```

*Illustrative sample, not a recorded run.*
