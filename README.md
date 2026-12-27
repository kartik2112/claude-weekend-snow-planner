# Weekend Snow Planner

A weekend ski and snowboard planner for **Cali Pass** holders (home resort: Dodge Ridge), covering:

- **Cali Pass, unlimited:** Dodge Ridge, Bear Valley, China Peak, Mountain High
- **Powder Alliance:** Sierra-at-Tahoe and Mt. Shasta Ski Park (drivable), plus 12 fly-to partners
- **Tahoe add-ons, paid:** Palisades Tahoe, Northstar, Heavenly, Sugar Bowl, Boreal (night skiing)
- **Destination trips, paid:** Mammoth, Park City, Snowbird, Deer Valley, Vail, Breckenridge, Aspen Snowmass
- **Epic Pass mode:** all 44 North American Epic Pass resorts (37 Vail-owned plus Telluride and the 6 Resorts of the Canadian Rockies), shown only when "I have an Epic Pass" is on

**Live site:** https://kartik2112.github.io/claude-weekend-snow-planner/

## What it shows

- A grid of resorts × weekends (Saturdays, Sundays, or the whole weekend), with holiday weekends highlighted
- A 16-day forecast for each resort, loaded live from [Open-Meteo](https://open-meteo.com/) on every page load: high/low temperature, snowfall, chance of precipitation, wind, and snow in the 3 days before
- Beyond 16 days, the 2015–2025 average for that week (typical high/low and the share of days with 1″+ of new snow)
- What each day costs you: Cali Pass days show no price, Powder Alliance days are free Sunday–Friday outside holidays, and everything else shows a lift-ticket price. You can also add a snowboard rental, for every resort or one at a time.
- A map view of whichever resorts are open in the list, with driving routes from an editable start address (OpenStreetMap Nominatim + OSRM)
- A Deals tab: flexible multi-day passes (Epic Day Pass, Mammoth Quad Pack+, Sierra 3-PAK, Dodge/Bear packs, Ikon Session), Palisades packs, advance-online prices and buddy discounts, with deadlines, totals, per-day prices, resort filters, favorites and hide
- A Cali Pass break-even calculator ("Pass value" tab): pass cost, day-ticket prices, Dodge Ridge and Bear Valley multi-day packs, and your planned days
- Live forecasts are fetched only for resort groups that are open, cached for 30 minutes
- A ski-in/ski-out filter
- **Chain controls now** for each California resort, loaded live from Caltrans' open chain-control feed when the page opens (refreshed every 10 minutes, no server or scheduled job). Each resort's chip in the List view (R1 / R2 / R3 chains, traffic held, road closed, or no chains) covers the checkpoints on its final approach, between a fixed gateway (e.g. SR-89 from Truckee for Palisades, I-80 from Kingvale for Sugar Bowl) and the resort, so it doesn't need your start address. Truck-only codes (MAX, MIN, truck turnarounds) are ignored. After **Show roads**, the resort panel and map popup also list every chain control along your actual drive from your start. Nevada, Utah and Colorado DOTs need API keys for their feeds, so out-of-state roads aren't covered. Works on the GitHub Pages site; inside Claude the page can't reach Caltrans.
- A **Caltrans road conditions** switch on the Map: live chain controls, full and lane closures, traffic cameras, message signs and road-weather stations for the part of California you're zoomed into (zoom level 7 or closer), refreshed every 5 minutes, plus rest areas and park & ride lots. Data comes from Caltrans' open CWWP2 feeds, so it works on the GitHub Pages site; inside Claude the page can't call other sites, so only rest areas and park & ride lots show there. CHP incidents, snow plows, highway info and traffic speeds have no open feed, so the map links to QuickMap at the same view for those.
- An **Events & après** switch (List view, off by default): après-ski parties, live music, festivals and competitions for the weekend appear under each resort's cell, with the full list in the resort drawer. Covers the 18 California, Tahoe and destination resorts. Dashed items marked *est.* aren't posted for 26/27 yet and are projected from last season.
- Switches for "I have a Cali Pass", high/low temperatures, and °F/°C

## Data

| File | What | Freshness |
|---|---|---|
| `data/resorts.json` | Resorts, coordinates, pass rules, holiday/blackout dates, ticket and rental prices | Prices checked Nov 12, 2026. Many are estimates (shown as `$~`); confirm on the resort's site. |
| `data/climate.json` | Weekly averages from the Open-Meteo archive, 2015–2025 | Static |
| `data/events.json` | Events, après and live music by resort (dated, ranges, or weekly) | Checked Nov 19, 2026 from each resort's events calendar |
| `data/caltrans_static.json` | Caltrans rest areas and park & ride lots (from QuickMap) | Checked Dec 26, 2026; status changes, refresh occasionally |
| `data/forecast.json` | Fallback forecast, used only if the live Open-Meteo request fails | Snapshot |

Prices are adult single-day weekend rates. Palisades, Northstar, Heavenly, Sugar Bowl and Boreal price by date, so the planner shows a typical advance-online price; window rates run higher.

Built with Claude.
