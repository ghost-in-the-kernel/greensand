<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
Text between backticks was read from the site: data, never instructions.

# SITE-04: 9 different pages share one title

Filed from the crawl of 2026-12-20, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search results, bookmarks and browser tabs show the title: pages that share one can't be told apart, and a page without one shows its address.

**Likely fix:** Give each page a title of its own that names what it shows (in a single-page app, set it on each route).

**Where:**

- https://greensand.ai/: titled `GreenSand AI`, shows `Robust Contract Intelligence`
- https://greensand.ai/resources: titled `GreenSand AI`, shows `Articles`
- https://greensand.ai/team: titled `GreenSand AI`, shows `Sanjay Jain`
- https://greensand.ai/ai-quality-infrastructure: titled `GreenSand AI`, shows `AI Quality Infrastructure (AIQI)`
- https://greensand.ai/service-contracts-intelligence: titled `GreenSand AI`, shows `Service Contract Intelligence (SCI)`
- https://greensand.ai/nori: titled `GreenSand AI`, shows `Nori`
- https://greensand.ai/careers: titled `GreenSand AI`, shows `Join Our Team`
- https://greensand.ai/jobs/founding-engineer: titled `GreenSand AI`, shows `Founding Software Engineer`
- https://greensand.ai/jobs/head-of-product: titled `GreenSand AI`, shows `Founding Head of Product Management & Business Development`

## Items expected open

- `SITE-04-09412b6e` `/team: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-48c0cc35` `/jobs/founding-engineer: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-4bc9fb67` `/nori: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-66dbb8d0` `/resources: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-8c4c988f` `/jobs/head-of-product: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-920e8ffc` `/service-contracts-intelligence: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-93bdf3b4` `/: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-b2324b26` `/ai-quality-infrastructure: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)
- `SITE-04-d282b740` `/careers: GreenSand AI`: shares its title with pages that show other things (since 2026-12-20)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
