<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-15: 5 pages have no main heading

Filed from the crawl of 2026-12-20, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix:** Give each page one h1 naming what it shows; the site's name in the header is not it.

**Where:**

- https://greensand.ai/: no h1 with words shown
- https://greensand.ai/resources: no h1 with words shown
- https://greensand.ai/team: no h1 with words shown
- https://greensand.ai/jobs/founding-engineer: no h1 with words shown
- https://greensand.ai/jobs/head-of-product: no h1 with words shown

## Items expected open

- `SITE-15-9b91e488` /jobs/head-of-product: has no main heading (h1) with words (since 2026-12-20)
- `SITE-15-9c16a042` /team: has no main heading (h1) with words (since 2026-12-20)
- `SITE-15-cf5b3008` /jobs/founding-engineer: has no main heading (h1) with words (since 2026-12-20)
- `SITE-15-d90b3e58` /resources: has no main heading (h1) with words (since 2026-12-20)
- `SITE-15-ffaee1b2` /: has no main heading (h1) with words (since 2026-12-20)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
