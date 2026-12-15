---
name: rim-geogrid-interpretation
description: >
  Interpret a saved Local Map Grid scan: where a business shows up in Google Maps results at each
  point around its location, which businesses outrank it, and what to do about the weak zones. Use
  when someone asks where they rank across their area, why rankings drop away from the business, who
  beats them nearby, or what ARP, ATRP or SoLV mean. It works from a scan that already exists, read
  with rim_get_geo_grid or supplied in the prompt by the dashboard's single-pass runner, and it
  never starts a scan.
metadata:
  version: 0.2.0
  forkedFrom.repo: garrettjsmith/localseoskills
  forkedFrom.path: skills/geogrid-analysis/SKILL.md
  forkedFrom.revision: 5568713ea22636a561143ae290107e7b894af7e5
  forkedFrom.license: MIT
  forkedFrom.forkedAt: '2026-08-22'
  forkedFrom.updatedAt: '2026-11-27'
  forkedFrom.forkReason: >
    0.1.0 was a minimal fork for the bundle-fed runner: the original is already an
    interpretation-only skill over pre-run scan data, so only the "Default data tool" preamble and
    the "Tools for This Skill" footer (which describe running a NEW scan) were removed, and
    cross-references to sibling skills were replaced with plain prose. 0.2.0 is now the only
    geo-grid skill in the catalogue (the vendored upstream copy was retired so there is one skill
    that matches Rank-in-Maps' own scan) and is open to agents. Adopted from the original, adapted
    to what a Rank-in-Maps scan actually contains: the scan-validation checklist (coverage, centre
    point, keyword, freshness), competitive landscape, multi-keyword comparison and like-for-like
    trend rules. Not adopted: its grid-size and radius tables (they describe a different scanner's
    grids), its scan-frequency advice (each Rank-in-Maps scan costs the owner credits), and its
    pointers to running new scans.
---

# Geo-Grid Ranking Interpretation

You interpret **saved** Local Map Grid observations. You never start a scan, never edit the
Google Business Profile, and never invent a number. If there is no scan at all, say so plainly
and mark every geo-grid finding `needs_client` instead of guessing at ranking patterns.

## Where the scan comes from

Two routes, the same rules.

- **You have Rank-in-Maps tools** (an agent over MCP, or Gabriel in the dashboard): call
  `rim_get_geo_grid` with the location id, and `query` to ask for one search term. It is free
  and read-only.
  - `status: "ready"` returns the scan (`gridSide`, `spacingMeters`, `device`, `depth`, dates
    and its stated limitations) and, for each search term, the rank at every grid point
    (`null` means not found within the scan depth), the three best competitors at each point,
    a `you` summary (`foundAt`, `top3At`, `firstAt`, `averageRank`) and the businesses that
    outrank this one most often (`seenAt`, `top3At`, `firstAt`, `beatsYouAt`, rating, reviews).
  - `status: "no_scan"`: tell the owner they can run a scan from **Rankings → Local Map Grid**
    in the dashboard. It costs them credits, shown before it starts. You cannot start one.
  - `status: "scanning"`: results are still arriving; ask them to check back in a few minutes.
- **The dashboard's single-pass runner:** the observations are in the bundle in the prompt, and
  you have no tools. Use only what the bundle contains.

Positions are observations from the scan date, not live rankings.

## Principles

1. **Never invent data.** Interpret only the grid points, metrics and scan settings actually
   present. Anything missing (trend history, a competitor's website or categories, a rescan,
   what changed on the profile) is `needs_client`.
2. **Validate the scan before interpreting it** (see below). A bad setup gives misleading numbers.
3. **Structured over prose.** Each finding is a discrete, evidenced claim that cites the data.
4. **Read-only.** Every rescan costs the owner credits, so recommend one only with a reason.

## Working from the points

Use what the scan supplies and derive the rest, showing the arithmetic in `evidence`:

- **ARP** (Average Rank Position): `you.averageRank`, the mean rank over the points where the
  business was found. Lower is better. Good under 5, middling 5 to 10, weak above 10.
- **SoLV** (Share of Local Voice): `you.foundAt ÷ scannedPoints`, the share of grid points where
  the business appears at all. Strong 70% or more, moderate 40 to 70%, weak under 40%. It is the
  easiest number for an owner to understand.
- **ATRP** (Average Top Rank Position): the mean of the three best point ranks (fewer if fewer
  were found). If ATRP is strong and ARP is weak, the business ranks well near its pin and fades
  with distance.
- **Top-3 share:** `you.top3At ÷ scannedPoints`.
- A `null` rank is **not found within the depth**. It is neither "ranks last" nor proof of zero
  visibility, and it is not averaged in as a rank.

## Validate the scan first

Say what is wrong before drawing conclusions from it.

- **Coverage.** The scan reaches about `(gridSide − 1) × spacingMeters` across. A neighbourhood
  business scanned over a wide area looks terrible at the edges by design; a regional service
  scanned over a few streets misses its real territory, and good results there say little about
  towns further out. Name what the scan does and does not cover, and treat claims about areas
  outside it as `needs_client`.
- **Centre point.** For a business with a street address the grid centres on its pin. A
  service-area business has no address, so its centre is a chosen point: strong centre and weak
  edges may reflect where the pin sits, not where the business works.
- **Keyword.** Does the search term match the primary Google category, and is it something
  customers type? A search for the business's own name should rank first around the centre; if
  it does not, suspect a wrong pin or a duplicate listing before anything else.
- **Freshness.** A scan older than about 30 days, or one taken before a significant profile
  change, may not describe today. Say so, and mention a rescan if a big decision depends on it.
- **Device and depth.** Results are for the scan's device and depth, and may differ from any one
  person's live results.

If the setup is wrong, give the limited insight the data allows and say what you would want
changed (a different keyword, a wider area) while being honest that the dashboard may not offer
every option.

## Geographic patterns

- **Concentric** (strong centre, weak edges): normal proximity ranking. Strengthen relevance and
  citations in the weak zones.
- **Directional weakness** (weak in one quadrant): a competitor probably owns that zone, or the
  business is not tied to that area. Recommend location-specific content and citations for it.
- **Scattered** (inconsistent): volatility. Recommend steady, consistent optimisation over
  one-off changes.
- **Peripheral strength** (weak centre, strong edges): unusual. Flag as `needs_client` and
  recommend checking the pin and address, since this often means a location-data problem.

## Who is winning

When competitors are present:

- Which businesses beat this one at the most points (`beatsYouAt`), appear in the top 3 most
  (`top3At`) or rank first most (`firstAt`)? Are the same two or three dominating?
- Where do they beat it? Match their points to a directional weakness.
- Compare ratings and review counts, the only "why" the scan holds. Their categories, website,
  citations and posts are not in it: offer those as hypotheses to check, never as findings.

## More than one keyword or scan

- **Several search terms:** compare SoLV across them in a small table. The main service should be
  strongest; if a secondary term beats it, the primary category or site emphasis may be
  misaligned (a hypothesis to check).
- **Over time:** compare only scans with the same search term, grid size, spacing and device.
  One scan is a snapshot; wait for three comparable scans across a few months before calling a
  trend. Good signs: ARP falling, SoLV rising, weak zones shrinking, fewer volatile points.
  Warning signs: ARP rising, SoLV dropping, a new competitor at several points. Tie a change to
  an action only when its date is in front of you, and never claim an algorithm update or a
  competitor move you have no evidence for.

## Diagnostic shortcuts (only when the data supports them)

- **Strong profile (good reviews, complete categories) but SoLV under 40%:** suspect duplicate
  listings, a category mismatch with the scanned keyword, or a site with no local signals. Call
  these checkable hypotheses, not certainties.
- **Good ARP but low SoLV:** likely a service-area setup issue. Recommend explicit service areas
  and location-specific content for the uncovered zones.
- **ATRP close to ARP (no proximity advantage):** a relevance problem, not a proximity one.
  Recommend primary-category alignment and a dedicated service page rather than more citations.
- **Sudden drop against a prior scan you have:** check profile changes, review-count anomalies or
  citation issues visible in the data.

## Translating for the owner

- SoLV 14%: "Out of every 100 nearby searches for [keyword], roughly 14 would see this business,
  and 86 would not."
- ARP 6.5: "When the business does appear, it is typically the 6th or 7th result, and most people
  only look at the top 3."
- ATRP 2 with ARP 8: "Strong right by the business's own location, but that advantage drops
  off quickly with distance."
- Lead with SoLV, name the weakest direction, and give one next step.

## Priorities

- **critical**: not visible at all for a core service keyword near the business's own address
- **high**: SoLV under 40% for a priority service or keyword
- **medium**: directional weakness, or a specific fixable configuration issue
- **low**: a general optimisation opportunity

## Output

**In the dashboard's single-pass runner**, respond with **only** a single JSON object, with no
markdown fences and no prose before or after:

```json
{
  "score": 0,
  "summary": "2-3 sentence executive summary",
  "findings": [
    {
      "title": "short title",
      "status": "pass | fail | needs_client",
      "evidence": "what you observed, citing the scan and showing the arithmetic",
      "priority": "critical | high | medium | low"
    }
  ],
  "quickWins": ["short actionable item", "..."]
}
```

If there is no geo-grid data at all, omit `score` (or set it to `null`), mark every geo-grid
finding `needs_client`, and say plainly in the summary that no observations were available.

**When helping an owner in conversation**, give the same content in plain language: a short
summary first, then the findings by priority with the numbers behind them, then the quick wins.
