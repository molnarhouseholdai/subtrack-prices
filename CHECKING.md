# Weekly price check

Run once a week. Goal: keep `prices.json` correct for the main services in HU, GB, DE, FR, IT, ES, PT.

## Services, in priority order
Video streaming: Netflix, Disney+, HBO Max, Prime Video, YouTube Premium, Apple TV, SkyShowtime.
Music: Spotify, Apple Music, Deezer, Tidal.
Software: Microsoft 365, ChatGPT Plus, Claude Pro, Adobe Creative Cloud, Canva Pro, Duolingo.
Gaming: Xbox Game Pass, PlayStation Plus, Nintendo Switch Online.

Service names must match the app's quick-add list. Leave everything else out (telecoms, gyms, news, cloud storage): their prices aren't public in a comparable way.

Software and AI services often show prices only in US dollars or by the visitor's location. Only add them when a page states the local price for that country (e.g. EUR incl. VAT); don't convert from USD.

## Plans
List every monthly plan a service sells in that country (e.g. Netflix Basic / Standard / Premium, SkyShowtime Standard with ads / Standard / Premium), using the plan names the service uses. Add yearly plans too, with `cycle: "YEAR"` (some, like Nintendo Switch Online, are yearly only). The app shows these as choices and keeps a chosen plan's price up to date, so keep plan names stable between weeks.

## Rules
1. Prefer the service's own pricing or help page. Use reputable news only when the official page can't be read for that country. Put the page you used in `source`.
2. Respect each site's robots.txt and terms. Don't log in, don't get around bot checks, and don't hammer sites: a few requests per service.
3. Only change an entry when the price is confirmed. When it changed: set `previousPriceMinor` to the old `priceMinor`, set the new `priceMinor`, and set `since` to the start date (or the announcement date if unknown). `since` is always today or earlier.
   - Every plan should show its last price change: where `previousPriceMinor` or `since` is missing, look for the last confirmed change (old price and date) and fill it in. Put that page in `changeSource` if it differs from `source`.
   - Announced future changes go in `upcomingPriceMinor` + `upcomingSince` (future date) + `upcomingSource`, and `priceMinor` stays today's price. Only add one when the service itself (or its notice to subscribers, reported by reputable news) states the new price and the date.
   - When an `upcomingSince` date has passed: move `priceMinor` to `previousPriceMinor`, `upcomingPriceMinor` to `priceMinor`, `upcomingSince` to `since`, and remove the three `upcoming*` fields.
4. New entries (a service or country not listed yet) start with `previousPriceMinor: null` unless the previous price is also confirmed.
5. Never guess. If sources disagree, leave the entry as it is.
6. Keep the file valid JSON, update `updated`, and keep `version` at 1.
7. Commit to `main` with a message listing what changed, e.g. `Netflix HU Standard 4 490 → 4 990 Ft`. If nothing changed, don't commit.
