# SubTrack price list

`prices.json` is the public list of official prices for streaming, music, software and gaming subscriptions that the SubTrack Android app downloads about once a day. It holds no personal data.

When a subscription in the app still has a service's previous price (`previousPriceMinor`), the app suggests the new one (`priceMinor`). Nothing changes without the user's tap.

## Format (version 1)

| Field | Meaning |
|---|---|
| `service` | Name as in the app's quick-add list, e.g. `Netflix`, `Spotify`, `HBO Max` |
| `country` | ISO code: `HU`, `GB`, `DE`, `FR`, `IT`, `ES`, `PT` |
| `plan` | Plan name as the service calls it |
| `currency` | `HUF`, `EUR`, `GBP`, ... |
| `priceMinor` | Current price in minor units (fillér, cents, pence): 4 490 Ft = `449000`, €15.99 = `1599` |
| `cycle` | `MONTH` or `YEAR` |
| `previousPriceMinor` | The price before the latest change, or `null` |
| `since` | ISO date the current price started (approximate when only a news date is known) |
| `source` | Where the price was checked |
| `changeSource` | Optional: where the last change (`previousPriceMinor`, `since`) was confirmed, when that's a different page |
| `upcomingPriceMinor` | Optional: an officially announced future price. Leave out when nothing is announced |
| `upcomingSince` | Optional: ISO date the announced price starts (in the future) |
| `upcomingSource` | Optional: where the announcement was confirmed |

How the weekly check updates this file is described in [CHECKING.md](CHECKING.md).
