# Streetlights One-Pager — Build Notes for Future Maintainers

**Page:** `site/streetlights/index.html` → https://egr-finance.vercel.app/streetlights/
**Built:** December 8, 2026
**Companion research (full sourcing, outside this repo):** `~/workspace/egr-streetlights/research.md`
**Extracted data (outside this repo):** `~/workspace/egr-streetlights/egr-lights.geojson`, `summary.json`, `egr-boundary.geojson`

## Purpose

A single-page, print-friendly resident explainer supporting a request that East Grand
Rapids standardize on warm streetlight color (2700K or lower) for all future
replacements, and swap the harshest white LED outliers early. It follows the house
rules of this repo's public pages: plain language, nonpartisan, every number sourced,
the author's own arithmetic labeled "inferred," and known gaps printed as gaps rather
than filled with estimates.

## Where every number on the page comes from

| Figure on the page | Value | Source |
|---|---|---|
| Consumers Energy streetlights in EGR | 437 | Consumers Energy public ArcGIS layer "StreetlightsOutage_PROD" (the data behind streetlights.consumersenergy.com), clipped to the EGR municipal boundary (OpenStreetMap polygon), pulled 2026-12-08 |
| LED | 227 (222 coded `LED` + 5 coded `LEDY`) | Same layer, `LAMPTYPE` field |
| High-pressure sodium | 207 | Same layer |
| Mercury vapor | 3 | Same layer |
| Cobra-head fixtures | 389 (381 `COB` + 8 `Cobra`) | Same layer, `FIXTURESUP` field |
| Post-top fixtures | 38 | Same layer |
| City-owned lights (incl. Gaslight Village) | **Count not published** — page prints the gap, never a total | City streetlights page (eastgrmi.gov/240/Streetlights) confirms city ownership; no inventory count exists in the budget, ACFR, commission packets, or city website |
| City-owned retrofit detail | 92 luminaries, final phase, Lakeside Dr.; three-year city retrofit completed 2017 | City Commission packet, May 1, 2017 (La Fave memo 3/20/2017) |
| Color temperature of existing LEDs | **Not published anywhere** — page prints the gap | GIS layer has no CCT field; no city document states a split |
| General Fund balance (FY2026) | $6,400,843 | FY2026 ACFR (year ended 6/30/2026), pp. 18/20, in Dec. 7, 2026 commission packet |
| General Fund unassigned balance | $6,155,632 (37.72% of GF expenditures + transfers out; policy floor 20–25%) | FY2026 ACFR, MD&A + p. 18 |
| Total governmental fund balances | $8,026,203 | FY2026 ACFR, p. 18 |
| Street lighting budget FY2026-27 | $132,000 | City Q1 FY2026-27 financial report, Oct. 19, 2026 commission packet |
| Street lighting actual FY2025 | $118,721 (electric service $102,705 of it) | City GL detail FY2025 (FOIA), Dept 101-448 |
| Per-fixture swap benchmark | $330–$1,200 installed | Documented municipal projects compiled by ThePricer: Marshfield WI (July 2024) ~$331/light actual; Wheaton IL (July 2025) ~$1,154/light decorative installed. Cross-check: Grand Rapids 2018 LED program ≈ $449/fixture (Government Technology) |
| Swap 227 LEDs | $74,910–$272,400 = 1.2–4.4% of unassigned balance | **Inferred:** 227 × $330–$1,200; percentages vs. $6,155,632 |
| Swap all 437 | $144,210–$524,400 = 2.3–8.5% of unassigned balance | **Inferred:** 437 × $330–$1,200 |
| Standardize warm at replacement | ≈ $0 marginal | Warm and cool LED fixtures are the same product class/price; the change is a spec/contract decision (see caveat below) |

## How the GIS extraction was done (2026-12-08)

1. Consumers Energy's streetlight outage map (streetlights.consumersenergy.com) is
   backed by a public ArcGIS FeatureServer layer named **StreetlightsOutage_PROD**
   (org `T2graiaSQnlmwwmp` on services.arcgis.com). The layer URL is exposed in the
   site's own `environment.config.json`.
2. All features were queried from that layer and clipped to the East Grand Rapids
   municipal boundary polygon (from OpenStreetMap/Nominatim).
3. Every one of the 437 features inside the boundary is coded `OWNERSHIP = UTIL` —
   the layer covers **Consumers-maintained lights only**. It says nothing about
   city-owned lights.
4. Aggregations (lamp type, fixture style, wattage) were computed from the clipped
   features and saved to `summary.json`; the clipped features are in
   `egr-lights.geojson`. Per-light fields available: lamp type, wattage, fixture
   style, shielding, feeder/circuit, billing account. **There is no
   color-temperature field.**

To re-run: query the same FeatureServer layer with the EGR boundary geometry as the
spatial filter (`geometryType=esriGeometryPolygon`, `spatialRel=esriSpatialRelIntersects`,
`outFields=*`, `f=geojson`), then recount by `LAMPTYPE` / `FIXTURESUP`.

## What is unknown or unpublished (do not "fix" these with estimates)

1. **No 4000K vs. 2700K split exists in any public source.** Never print one. A
   January 2023 resident Facebook post claimed most residential lamps were 2700K
   with some 4000K outliers — anecdotal, unverified, and in tension with Consumers'
   stated practice (Empire Village minutes, June 4, 2019: Consumers standardized on
   4000K for the HPS-to-LED transition; its "Lighting the Way" guide lists 3000K
   post-tops replacing HPS post-tops and 4000K post-tops replacing MV/MH ones).
2. **No combined citywide light total.** City-owned count is unpublished. The page
   prints "437 Consumers lights + city-owned lights (count not published)" in
   substance. A FOIA to EGR Public Works for the city's streetlight inventory is
   the only way to close this gap.
3. **Benchmark costs are not quotes.** The 437 lights are Consumers' fixtures; the
   city cannot swap them unilaterally. Early swaps of working fixtures are
   fee-based and priced by a Consumers quote (its "Lighting the Way" guide;
   GU-LED tariff §E). Failed-fixture replacement is done by Consumers at no cost
   to the city (guide; tariff §H) — which is why the at-replacement spec change
   is ≈$0. A 2019 Empire Village data point (~$1,800/light to opt out of the
   utility program entirely) is a different transaction and is **not** used on
   the page.
4. **Do not resurrect the tariff-inferred count (~475–713 lights)** that an early
   draft of the research computed from the electric bill ÷ per-light tariff. It
   was only an order-of-magnitude cross-check and is superseded by the GIS count.

## Research summary (copied in so this repo is self-contained)

- **Fleet (Consumers GIS, Dec. 2026):** 437 lights — LED 227 (51.9%), HPS 207
  (47.4%), MV 3 (0.7%). Cobra-head 389 (89.0%), post-top 38 (8.7%), other 10.
  Wattage clusters: 100W ×205 (nearly all HPS); 40W ×133 and 54W ×55 (most LEDs).
- **Forward-looking point:** the 210 non-LED lights (48.1%) will convert to LED —
  Consumers replaces failed traditional lights with LED and HPS support is ending.
  The live decision is the color temperature of those conversions.
- **City money (FY2026 ACFR):** General Fund $6,400,843 total / $6,155,632
  unassigned (37.72% of GF expenditures + transfers out; policy floor 20–25%).
  Total governmental fund balances $8,026,203. GF revenue $15,438,082;
  expenditures $14,648,640. (Prior year FY2025: GF $7,281,401, unassigned
  $6,511,815, total governmental $11,522,461.)
- **Street lighting dept (101-448):** FY2025 actual $118,720.80 (electric service
  $102,705.30 = 86.5%); FY2025-26 amended budget $123,200; FY2026-27 budget
  $132,000. Consumers bills its lights under MPSC Rate GU-LED at $10.57–$17.97
  per light per month, all-in (tariff as filed Apr. 24, 2026, Case U-21870).
- **History:** 2018 Consumers audit found a net overcount of 11 lights, refunded
  $3,610.23, and converted 38 MV lights to LED at no cost (EPA rule). The city
  completed its own three-year LED retrofit of city-owned lighting in 2017
  (final phase: 92 luminaries on Lakeside Dr., Ada Electric ≤ $14,630).
- **Cost scenarios (benchmark arithmetic, inferred):** swap 227 LEDs
  $74,910–$272,400 (1.2–4.4% of unassigned); swap all 437 $144,210–$524,400
  (2.3–8.5%); convert the 210 HPS/MV now $69,300–$252,000 (1.1–4.1%);
  standardize at replacement ≈ $0. At the Grand Rapids midpoint (~$449/fixture):
  227 LEDs ≈ $101,923; all 437 ≈ $196,213.

## Addendum (Dec. 8, 2026): "What else the city is paying for" section

Added at David's request — neutral context, explicitly not a ranking. All figures
from the FY2026 ACFR governmental-funds and proprietary-funds statements:

| Item on the page | Figure | ACFR detail |
|---|---|---|
| Roads | $6.07M spent FY2026 | Major Streets Fund expenditures $3,572,313 + Local Streets Fund $2,497,324 = $6,069,637 |
| Public safety | $5.88M/yr | General Fund public safety expenditures FY2026: $5,876,645 (largest GF current category) |
| Water and sewer | $5.07M/yr | Water & Sewer enterprise fund operating expenses FY2026: $5,067,422 (revenue from charges: $5,424,293) |
| Parks bond projects | $1.75M spent FY2026; $1.46M remaining | Capital Project Parks fund: expenditures $1,750,581; ending fund balance $1,457,354 (2022 parks bond proceeds) |
| Debt payments | $1.14M in FY2026 | Governmental debt service: principal $780,000 + interest $359,181 = $1,139,181; governmental debt outstanding $9,839,016; Parks Millage (2022 GO bonds) and Playground Millage (2025 GO bonds) funds both run to FY2042 |
| Pension + retiree health | $6.49M owed | MD&A long-term liabilities: net pension liability $2,746,434 + OPEB liability $3,746,515 = $6,492,949 |

## Opinion section (added Dec. 8, 2026): "What the AI recommends"

The page carries one opinion section, placed after "The ask" (section 6) and
before the sources block. It is **labeled opinion and fenced off from the
sourced figures**: the section sits in a dashed-border box headed by an
"Opinion — not city data" tag, with an explicit note that everything above it
is sourced fact and this section is judgment. No figure in the recommendation
introduces new numbers — it only reuses figures already sourced on the page
(210 future conversions; $74,910–$272,400 early-swap range; $132,000/yr
street-lighting budget).

The recommendation as published:

1. **Set the standard now, while it's free.** Every sodium light Consumers
   replaces becomes an LED. A warm standard — 2700K or lower — adopted today
   costs ≈ $0 and decides the color of 210 future lights before they go up.
2. **Don't pay for a mass swap.** Replacing working LEDs early
   ($74,910–$272,400) is the worst-value version of this idea. Swap only the
   harshest white outliers — the corners residents actually complain about —
   inside the existing $132,000-a-year street-lighting budget.
3. **Publish the inventory.** One page listing every light, its owner, and its
   color temperature ends this argument permanently. Right now, nobody can
   even say how many harsh-white lights there are.

### No per-AI votes panel (David's decision, Dec. 8, 2026)

The opinion section originally ended with an "AI votes" mini-panel in the
style of the parking-deck bond guide, containing a single vote (Muse/Spark —
Yes). On 2026-12-08 David decided against a per-AI votes panel: he wants
**one general AI recommendation**, not separate votes. The panel (heading,
`<ul class="votes">`, and the Muse vote entry) was removed the same day; the
section now presents only the three recommendations above under the
"Opinion — not city data" label, and its intro line reads "one general AI
recommendation."

A Grok vote had been requested by email on 2026-12-08, before this decision.
It is **no longer needed** — if a reply arrives, do not add it to the page.
Do not reintroduce a votes panel unless David asks for one.

## How to update this page

- **New ACFR (each December):** update the fund-balance figures and the
  percentages in the cost table (recompute against the new unassigned balance).
- **New GIS pull:** re-run the extraction above; update the fleet counts, the
  chart bar widths (chart 1 scale: 2 px per light, axis 0–250; chart 2 scale:
  500 px = unassigned balance), and the scenario table (counts × $330–$1,200 —
  refresh the benchmark range too if newer municipal projects publish costs).
- **If Public Works ever publishes a city-owned inventory:** add it as its own
  line — still do not merge it into the Consumers count without noting the two
  owners, and add city-owned swap scenarios at the same benchmark rates.
- **If Consumers publishes CCT data or the city adopts a spec:** replace the
  "not published" gap language with the sourced figure and date.
- Keep the byline and sourcing standard: resident-built, self-funded, not
  affiliated with the City of East Grand Rapids, Kent County, or any campaign.
