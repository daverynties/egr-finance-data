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
| General Fund balance (FY2026) | $6,400,843 | FY2026 ACFR (year ended 6/30/2026), pp. 18/20, in Dec. 7, 2026 commission packet. **Removed from the page Dec. 8, 2026** (streetlight-only scope — see update note below) |
| General Fund unassigned balance | $6,155,632 (37.72% of GF expenditures + transfers out; policy floor 20–25%) | FY2026 ACFR, MD&A + p. 18. Still on the page, but only as the cost section's yardstick (scenario percentages + reserve comparison chart) |
| Total governmental fund balances | $8,026,203 | FY2026 ACFR, p. 18. **Removed from the page Dec. 8, 2026** (same scope change) |
| Street lighting budget FY2026-27 | $132,000 | City Q1 FY2026-27 financial report, Oct. 19, 2026 commission packet |
| Street lighting actual FY2025 | $118,721 (electric service $102,705 of it) | City GL detail FY2025 (FOIA), Dept 101-448 |
| Per-fixture swap benchmark | $330–$1,200 installed | Documented municipal projects compiled by ThePricer: Marshfield WI (July 2024) ~$331/light actual; Wheaton IL (July 2025) ~$1,154/light decorative installed. Cross-check: Grand Rapids 2018 LED program ≈ $449/fixture (Government Technology) |
| Swap 227 LEDs | $74,910–$272,400 = 1.2–4.4% of unassigned balance | **Inferred:** 227 × $330–$1,200; percentages vs. $6,155,632 |
| Swap all 437 | $144,210–$524,400 = 2.3–8.5% of unassigned balance | **Inferred:** 437 × $330–$1,200 |
| Standardize warm at replacement | ≈ $0 marginal fixture cost, plus an unpriced special-order surcharge | Warm and cool LED fixtures are the same product class/price. But the restored standard is 2700K, which is a special order under Consumers' GU-LED tariff — the page's cost table now carries an asterisk: fixtures ≈ $0 extra, plus Consumers' monthly special-order charge, unpriced until quoted (see the Dec. 8 reversal note below) |
| AMA recommendation | 3000K or lower for community lighting | American Medical Association, Council on Science and Public Health, "Human and Environmental Effects of Light Emitting Diode (LED) Community Lighting" (2016). Cited on the page in "The ask" and in Sources. (An AMA sentence was cut in an early round for lacking a source in research.md; this citation is the source.) |
| Per-light rent, effective | ~$235/light/year, all-in | **Inferred:** FY2025 electric service $102,705 ÷ 437 lights. The page notes that line also covers city-owned lights' power, so the true per-light rent is somewhat lower |
| Owning an all-LED fleet | ~$70–$100/light/year | **Inferred benchmark:** electricity ~$20–25 + contracted maintenance ~$30–60 + replacement reserve ~$15/yr |
| Rent-vs-own gap | On the order of $50,000/year | **Inferred:** raw arithmetic is 437 × ($235 − $70–100) ≈ $59,000–$72,000/yr, before the downward adjustment the page notes (the $102,705 line also carries city-owned lights' power). Page states "on the order of $50,000 a year," labeled inferred, in a compact note beside the ownership caveat — added Dec. 8, 2026 so the page backs the Facebook comment's claim |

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
   the only way to close this gap. **(Dec. 8, 2026: David declined the FOIA
   route — the gap stays printed on the page as-is. Do not file one unless he
   reverses this.)**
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

## Addendum (Dec. 8, 2026): "What else the city is paying for" section — REMOVED

This section (roads, public safety, water & sewer, parks bonds, debt, pension/OPEB,
all from the FY2026 ACFR) was added and then **removed the same day on David's
instruction: "this is a streetlight discussion only."** Do not re-add it. The page
covers streetlights only: the lights, the gaps, the street-lighting budget, the
costs, the ask, the recommendation, the resolution. The General Fund unassigned
balance ($6,155,632) stays on the page **only** as the yardstick in the cost
section (scenario percentages and the reserve comparison chart). At the same
time, the old section 3 ("What East Grand Rapids has") was slimmed to the
street-lighting budget alone ($132,000 FY2026-27 budget; $118,721 FY2025 actual,
of which $102,705 electric service), and the hero metric that showed the $6.16M
reserve now shows the $132,000 street-lighting budget instead. The removed
section's ACFR figures remain documented in `~/workspace/egr-streetlights/research.md`
if they are ever needed for a different page.

## Update (Dec. 8, 2026): standard changed to 3000K; map and draft resolution added

**3000K, not 2700K.** The proposed standard was changed from "2700K or lower" to
"3000K or lower" everywhere on the page (standfirst, cost table, the ask, the
ownership caveat, the AI recommendation, meta description). Reason, stated on the
page in "The ask": 3000K is the warmest fixture Consumers Energy offers as
standard — their "yellow" option, already their standard replacement when a
sodium post-top fails. 2700K exists only as a special order under Consumers'
GU-LED tariff, at an extra monthly charge per light, so a 2700K ask would have
broken the page's "≈ $0 at replacement" point. Historical references are
unchanged (old sodium ≈ 2200K). The only remaining "2700K" text on the page is
that explanation sentence — it is not proposal language.

**Map.** Section 1 now carries an inline-SVG map generated from
`egr-lights.geojson` + `egr-boundary.geojson` (no external tiles or libraries):
the OSM boundary polygon as an outline, one dot per light colored by `LAMPTYPE`
(LED + LEDY = 227, pale blue; HPS = 207, warm amber; MV = 3, muted gray),
projected equirectangularly with a cos(latitude) longitude correction, with
small labels for Reeds Lake, Wealthy St, Lake Dr, Breton Rd, and Plymouth Ave,
and a legend with the counts. Caption states the data is Consumers' own GIS
inventory (Dec. 2026) and that city-owned lights are not in it. To regenerate,
re-run the projection over a fresh GIS pull and recount by `LAMPTYPE` — the dot
counts must match the fleet counts exactly.

**Draft resolution.** A new final section, "The ask, in words the commission can
adopt," presents a three-clause draft, labeled as a draft offered for the
commission's use and not an official city document. As published:

1. The City Commission requests that Consumers Energy specify LED streetlight
   fixtures of 3000K or lower for all replacements and new installations within
   the City of East Grand Rapids;
2. directs the City Manager to make that request in writing and report back on
   Consumers' response;
3. and requests a published inventory of every streetlight in the city —
   location, owner, fixture type, and color temperature — updated as
   replacements occur.

**Declined additions (David, Dec. 8, 2026).** Two things were considered and
rejected; do not add them: (1) a FOIA to Public Works for the city-owned
streetlight inventory (see the note in "What is unknown," item 2); (2) savings
math — no LED-conversion savings estimate and no rent-vs-own cost comparison
appears on the page, even though the underlying figures exist in the research.
The page's cost content is limited to the fixture-swap benchmark scenarios.
**(Partially superseded later the same day:** the rent-vs-own comparison was
added in compact, inferred-labeled form — see the update section below. The
LED-conversion savings estimate remains off the page.)

## Opinion section (added Dec. 8, 2026; REMOVED later the same day — see the final update note): "What the AI recommends"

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
   replaces becomes an LED. A warm standard — 3000K or lower — adopted today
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

## Update (Dec. 8, 2026, later): standard flipped BACK to 2700K; street grid; comment-backing additions

David's direction, same day: "we need all this to be in the 1 pager; the
comment stays high level" — the (still unposted) Facebook comment's claims must
all be backed on the page. And he rejected the "3000K is the realistic ask"
framing outright: **the ask is 2700K again** ("even 3000 is too much. its just
a special order and prob the same price"). Full history, so nobody flips it
again without his say-so: page launched at 2700K → swept to 3000K (catalog
logic, earlier update above) → **restored to 2700K** on David's explicit
decision. 3000K now appears on the page only as (a) the factual statement of
Consumers' warmest *stock* fixture, (b) the AMA's 3000K-or-lower ceiling,
which 2700K satisfies, and (c) the factual "no 4000K/3000K split is published"
gap language. Do NOT present 3000K as the recommended compromise anywhere.

What changed:

1. **Standard restored to "2700K or lower"** in the standfirst, meta
   description, cost table, ownership caveat, "The ask," the AI
   recommendation, and resolution clause 1. The honesty machinery is kept:
   the page states plainly that Consumers' warmest stock fixture is 3000K,
   that 2700K/2200K are tariff special orders at a quoted monthly adder, and
   that the adder is unpriced until Consumers quotes it. The cost table's
   first row now reads "≈ $0 extra*" / "~0%*" with a footnote: fixtures cost
   the same; the special-order charge is unpriced until quoted; the
   resolution asks for the quote.
2. **"Warmer is possible" block** in "The ask" ("The one obstacle is
   paperwork, not price"): 2700K and even 2200K aren't in Consumers' standard
   lineup, but the GU-LED tariff allows special orders at an added monthly
   per-light charge set by quote; fixtures cost about the same as standard
   ones — the charge pays for non-standard stock; 2700K and 2200K would
   *likely* price about the same (the page marks "likely, not certain").
   Provenance: GU-LED tariff special-order provision (research.md §3.3);
   fixture price parity from the same retail/municipal benchmarks used
   elsewhere on the page; the "likely" is judgment and is flagged as such.
3. **Resolution clause 2** now asks for the quote. The resolution as currently
   published:
   1. The City Commission requests that Consumers Energy specify LED
      streetlight fixtures of 2700K or lower for all replacements and new
      installations within the City of East Grand Rapids;
   2. directs the City Manager to make that request in writing, ask
      Consumers Energy to quote special-order pricing for 2700K and 2200K
      fixtures, and report back on Consumers' response;
   3. and requests a published inventory of every streetlight in the city —
      location, owner, fixture type, and color temperature — updated as
      replacements occur.
4. **AMA line, sourced.** "The ask" now cites the American Medical
   Association's 2016 guidance (Council on Science and Public Health, "Human
   and Environmental Effects of Light Emitting Diode (LED) Community
   Lighting"): color temperatures of 3000K or lower for community lighting.
   Also added to the page's Sources paragraph, along with the GU-LED tariff.
5. **Rent-vs-own note** beside the ownership caveat (section 4): ~$235/light/
   year effective rent (inferred: $102,705 ÷ 437, with the city-owned-power
   caveat printed) vs. ~$70–$100/light/year to own an all-LED fleet
   (electricity ~$20–25 + contracted maintenance ~$30–60 + ~$15 replacement
   reserve), a gap "on the order of $50,000 a year," every derived figure
   labeled inferred with the arithmetic shown. This is the math behind the
   Facebook comment's "tens of thousands a year more than owning" line.
6. **Kelvin scale visual** in "The ask": a gradient strip (2000–4500K) with
   markers at 2200K (old sodium), 2700K (the ask), 3000K (Consumers' warmest
   stock), 4000K (harsh white). It fit without crowding the page, so it was
   included.
   *Label-overlap fix (Dec. 8, 2026):* the original two-row label layout
   (rows 20 units apart) collided — worst for the 2700K/3000K pair at the
   mobile 18-unit font size. The scale was reworked to an alternating
   layout (viewBox now 720×104): 2700K and 4000K labels sit above the bar,
   2200K and 3000K below, each centered on its unchanged tick (x = 119.6 /
   243.6 / 318 / 566); "3000K — Consumers' warmest stock" was shortened to
   "3000K — warmest stock". Verified computationally with real Source Sans 3
   text metrics and a conservative 0.52 em/char estimate at both the 13-unit
   desktop and 18-unit mobile sizes: no label pair overlaps and nothing
   clips the viewBox (tightest same-row gap 15.9 units under the
   conservative estimate at 18 units, 33.5 with real metrics).
7. **AI recommendation #1** now recommends the 2700K standard *and* asking
   Consumers to quote the special-order charge in the same motion.

**Street grid added to the map.** Road geometry: OpenStreetMap via the
Overpass API — query: `way["highway"~"^(motorway|trunk|primary|secondary|
tertiary|unclassified|residential|living_street)(_link)?$"]` over the EGR
bbox, pulled 2026-12-08 (696 ways). Raw response saved outside the repo at
`~/workspace/egr-streetlights/osm-roads-overpass.json`. (Fetch note: POST to
Overpass is egress-blocked on this machine and overpass-api.de returned 502
"at capacity" repeatedly; the successful pull was a GET to overpass-api.de.)
Rendered as light gray lines clipped to the boundary, beneath the dots:
residential/unclassified thin (`--line`), tertiary mid, primary/secondary
heavier (`--line-strong`). Labels added in the existing style: Robinson Rd,
Cascade Rd, Hall St (existing labels kept: Reeds Lake, Wealthy St, Lake Dr,
Breton Rd, Plymouth Ave). Attribution "© OpenStreetMap contributors" added to
the map note and Sources.

**Projection correction.** The earlier map note in this file said the map was
"projected equirectangularly with a cos(latitude) longitude correction." That
was wrong. The map actually uses an **independent linear stretch** of the
boundary bbox into the 720×716 viewBox — x: lon −85.6300654…−85.5885659 →
24…696; y: lat 42.9306788…42.9608504 → 692…24 — verified 2026-12-08 against
all 145 boundary vertices (exact at 0.1-unit rounding). Roads were projected
with the same mapping, simplified with Douglas-Peucker (0.7-unit tolerance),
and clipped to the boundary polygon via an SVG clipPath. To regenerate the
map: re-pull the GIS layer and the Overpass query, project both with the
formula above, and verify the dot counts still match the fleet counts
(LED 227 / HPS 207 / MV 3 = 437) before publishing.

## Update (Dec. 8, 2026, final): "What the AI recommends" section REMOVED

On David's instruction (2026-12-08), the entire opinion section — section
heading, the fenced "Opinion — not city data" box, its intro line, and the
three recommendations — was **removed from the page**. The page is now six
sections: 1 The lights, 2 The gaps, 3 The street-lighting budget, 4 The cost
of going warm, 5 The ask, 6 Draft language (the resolution renumbered from 7
to 6; the cost-table footnote's cross-reference updated to match). The text
of the removed recommendations is preserved in the "Opinion section" chapter
above for the record only. **Do not re-add an AI-recommendation or opinion
section to this page unless David explicitly asks for one.** (The
`.opinion-*` CSS classes remain in the stylesheet, unused.)

## Update (Dec. 8, 2026, later still): wildlife block added; map labels corrected; mobile pass

Three changes in one build, all on David's instruction (2026-12-08).

### 1. Wildlife block (section 5, "The ask," after the bottom-line box)

David asked for the nature case for warm light, in two movements: what the
light does tonight, and what it does over years. The block as published
(new `.wildlife` box, two paragraphs):

> **What the light does to the animals.** It is the blue in the light that
> does most of the harm. 4000K white is rich in it; 2700K has far less — and
> blue scatters in the air, so white light brightens the whole sky, not just
> the street. Moths and other night insects home in on blue-rich lamps and
> circle them until they drop: in one field study, white LEDs left about
> half as many moth caterpillars in hedgerows as unlit stretches, a worse
> toll than the sodium lamps they replaced. Light-shy bats — Michigan's
> little brown bat is one — avoid white-lit streets and lose the hunting
> ground along them; in experiments they were as active under red light, the
> warm end of the spectrum, as in darkness, but shunned white light.
> Migrating birds pulled into bright light circle it instead of passing, and
> some strike lit buildings.
>
> **And over the years.** Given time, the small harms compound. Light
> pollution is now named in the research literature as one of the drivers of
> insect declines — and insects are pollinators, and food for the birds,
> bats, and fish around them. Under street lamps, night pollinators visited
> flowers 62% less often in one study, and a study plant set 13% less fruit.
> Light is also the calendar wildlife lives by — when to breed, flower,
> migrate, rest — and artificial light shifts those schedules, so species
> fall out of step with the food and mates they are timed for. In the water,
> the zooplankton that should rise to the surface at night to graze on algae
> stay deep under a lit sky, and the algae grow unchecked: the first step
> toward a murkier lake. Nothing dramatic dies in a single night. The
> light-tolerant species settle in around the lamps, the light-shy ones thin
> out, and year by year the neighborhood holds fewer kinds of living things.

**Source for every claim** (also added, in short form, to the page's Sources
paragraph):

- *Blue content is the mechanism; blue scatters → skyglow; 3000K-or-lower
  guidance for wildlife* — DarkSky International, guidance on blue light and
  skyglow (darksky.org: "Blue-rich white light scatters more easily in the
  atmosphere, increasing skyglow").
- *Insects drawn to lamps, flight-to-light, circling/exhaustion* — Owens &
  Lewis, "The impact of artificial light at night on nocturnal insects: A
  review and synthesis," *Ecology and Evolution* 8(22):11337–11358 (2018),
  DOI 10.1002/ece3.4557.
- *"About half as many moth caterpillars… worse than sodium"* — Boyes et
  al., "Street lighting has detrimental impacts on local insect
  populations," *Science Advances* 7(35):eabi8322 (2021): moth caterpillar
  abundance in hedgerows 52% lower under white LED than unlit stretches,
  vs. 41% lower under sodium; sodium "largely lack blue light, which
  insects are most sensitive to."
- *Bats* — Spoelstra et al., "Response of bats to light with different
  spectra," *Proceedings of the Royal Society B* 284:20170075 (2017):
  Myotis and Plecotus bats avoided white (and green) light and were equally
  abundant/active under red light and darkness. The little brown bat is
  *Myotis lucifugus*, a Michigan species. Note the study tested red light,
  not 2700K; the page phrases it as "red light, the warm end of the
  spectrum," which is what the study supports.
- *Migrating birds* — Van Doren et al., "High-intensity urban light
  installation dramatically alters nocturnal bird migration," *PNAS*
  114(42):11175–11180 (2017): birds drawn in, circling, disoriented;
  collisions with lighted structures. (The study did not test spectrum; the
  blue/skyglow worsening is carried by the DarkSky mechanism sentence, not
  attributed to this study.)
- *Light pollution as a driver of insect declines; insects as food-web
  base* — Owens et al., "Light pollution is a driver of insect declines,"
  *Biological Conservation* 241:108259 (2020), DOI
  10.1016/j.biocon.2019.108259.
- *Pollination −62% visits, −13% fruit set* — Knop et al., "Artificial
  light at night as a new threat to pollination," *Nature* 548:206–209
  (2017), DOI 10.1038/nature23288 (fruit set measured on the focal plant
  *Cirsium oleraceum*; the page says "a study plant").
- *Timing/phenology shifts* — Sanders et al., "A meta-analysis of
  biological impacts of artificial light at night," *Nature Ecology &
  Evolution* 5:74–81 (2021), DOI 10.1038/s41559-020-01322-x (126 studies;
  strong responses in hormone levels incl. melatonin, daily-activity onset,
  life-history traits, seasonal phenology).
- *Zooplankton DVM suppressed → algae graze less* — Moore et al., "Urban
  light pollution alters the diel vertical migration of Daphnia,"
  *Verhandlungen der Internationalen Vereinigung für Limnologie* 27:1–4
  (2000): urban skyglow reduced Daphnia migration amplitude/magnitude in a
  suburban lake; the paper's stated mechanism is that zooplankton grazing
  influences water quality. Printed as mechanism only — **no claim is made
  about Reeds Lake's current state.**
- *Community re-sorting (light-tolerant replace light-sensitive)* —
  qualitative summary of Sanders et al. 2021 (population/community
  responses; some species benefit, others decline) and Sanders & Gaston,
  "How ecological communities respond to artificial light at night,"
  *Journal of Experimental Zoology A* 329:394–400 (2018).

**DROPPED claim — fireflies.** David's brief suggested fireflies ("less
blue-rich light interferes less"). The best peer-reviewed source contradicts
it: Owens & Lewis, "Narrow-spectrum artificial light silences female
fireflies," *Insect Conservation and Diversity* (2021), DOI
10.1111/icad.12487 — *all* colors tested suppressed courtship, and bright
**amber** light had the *greatest* impact on female receptivity, because
amber overlaps fireflies' own signal color; Owens's Tufts dissertation
(2022) found the same. For fireflies, what helps is darkness (and red light
was least disruptive in field work) — not warm white. **Do not add a
firefly-warmth claim to this page; it would be wrong.** Fireflies are
therefore not mentioned in the block at all.

### 2. Map label corrections (computed from OSM geometry, not eyeballed)

Anchors were recomputed from `osm-roads-overpass.json` using the map's own
projection (min/max fit of the boundary bbox reproduces all 145 SVG boundary
vertices to ≤0.05 units): densified points along each named road, kept only
points inside the boundary polygon, anchor placed on the road or offset
~7–8 units perpendicular. Distances below are anchor-to-road, re-measured
from the edited file:

| Label | Old anchor (dist) | New anchor (dist) |
|---|---|---|
| Breton Rd | (604.8, 386.0) — 256.1, on the wrong road entirely | (354.3, 500.7) — 8.0, rotated −90 on the real Breton line (x≈346) |
| Wealthy St | (178.9, 104.8) — 67.8 | (173.9, 180.3) — 7.0 |
| Lake Dr | (502.8, 361.6) — 64.5 | (466.9, 423.4) — 7.0 (nearest in-boundary road point to the old label, offset SW) |
| Cascade Rd | (596, 114) — 21.3 | (601.0, 100.6) — 7.0 |
| Robinson Rd | (292, 68) — 13.8 | (290.2, 61.1) — 6.7, tightened onto the in-boundary segment |
| Plymouth Ave | (86.6, 408.1) — unchanged per instruction (anchor-point distance measures 23.0; the rotated text column crosses the road) |
| Hall St | (400, 456) — unchanged (5.6) |
| Reeds Lake | (376.4, 155.7) — unchanged: no water polygon is derivable from the saved highway-only Overpass pull, and two fresh Overpass queries for `natural=water` in the bbox (Dec. 8, 2026) returned no ways, so there was nothing to center on |

### 3. Mobile pass (readers arrive from Facebook on phones)

No headless browser exists on this machine, so the 390px check was done by
full HTML parse (clean), a CSS fixed-width audit, and effective-size
arithmetic; the only fixed pixel width on the page was the cost table's
`min-width:520px`, now overridden on small screens. All changes are in one
`@media screen and (max-width:760px)` block, so **print rendering is
untouched**:

- Map labels: `.map-label` font-size 12.5 → 20 units on small screens. At a
  390px viewport the map renders ~308px wide (scale ≈0.43), so labels go
  from ~5.3px effective (illegible) to ~8.6px. Corrected positions kept.
- Chart text (bar charts + Kelvin scale): 13 → 18 units (~7.7px effective),
  same reasoning.
- Cost table: `min-width:0`, font .8rem, tighter cell padding at ≤760px —
  the 3-column table now fits the phone width and wraps instead of forcing
  a 520px scroll region (`.table-wrap` keeps `overflow-x:auto` as backstop,
  so the page itself can never overflow horizontally from the table).
- Top bar: the brand's "— an independent explainer" span is hidden on small
  screens so the brand + date chip fit one line.
- Already fine and unchanged: both SVGs are `width:100%`/`height:auto` with
  viewBoxes (scale, never overflow); the metric grid stacks 2×2 at ≤760px;
  body text is 16px; the resolution and wildlife boxes are normal flow text
  and wrap.

## Update — December 9, 2026 (after City Manager reply)

The city's streetlights page (eastgrmi.gov/240/Streetlights) DOES state color temperatures, so the
earlier "nobody publishes the color" claim was removed. What the city page says: Consumers cobra-heads
convert to 4000K; city-owned Gaslight Village decorative flame bulbs 2200K and top posts 2700–3000K;
Lakeside Dr. 2800K; Edgemere–Belvedere 3000K; San Lucia/San Lue Rae 2800K. It gives no light counts.
Consumers' "Lighting the Way" guide: all cobras 4000K; 3000K only for post-tops replacing HPS post-tops.
GU-LED tariff: special-order surcharge "may apply" (softened from "adds"). Still true: no per-light
color field in the GIS data, no count of city-owned lights. Added the city's FHWA/4000K note for balance.

## Update 2026-12-14

- **Ask moved: 2700K or lower → 3000K or lower** (David's decision, Dec 14, after Ann Arbor's written answers). Rationale printed on the page: FHWA research floor 3000K, AMA ceiling 3000K, warm end of EGR's city-owned range, Ann Arbor staff's retrospective 3000K preference. "Or lower" retained so a same-price 2700K quote can still be taken. Page, draft resolution, Kelvin scale, and meta updated; original 2700K ask acknowledged in section 5 text.
- **New section 6, "What the city and Ann Arbor said":** dated correspondence record Dec 8–14 (resident letters, City Manager replies Dec 9/10, Ann Arbor inquiry and Cyrus Naheedy's Dec 11 written answers quoted verbatim). Raw emails deliberately NOT published: summary + key quotes only, full text available on request; Shea Charles's watts/Kelvin conflation stays out of public materials by standing decision. Resolution renumbered to section 7.
- **Ann Arbor per-light cost added to section 4:** ~$306/light ($1.25M cap / 4,087 lights, shields + spares included, 80% grant-funded). Scaled inferred figures: 227 LEDs ≈ $69K, all 437 ≈ $134K, with catches printed (HPS→LED conversion vs color-only swap, scale, Consumers ownership).
- Dec 14 email sent to City Manager (cc commission inbox, no clerk cc) forwarding Naheedy's full reply and stating the updated 3000K-or-lower ask; pending step is commission direction to staff to request Consumers' special-order quote.
