<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-31: The site answers at two names, https://greensand.ai and https://www.greensand.ai, neither sending visitors to the other

Filed from the crawl of 2026-12-20, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Search engines see every page twice, at two addresses, and split its ranking between them; links and shares point at both.

**Likely fix:** Pick one name and redirect the other to it with a 301 (one setting in most hosts and CDNs): https://www.greensand.ai/ to https://greensand.ai/, say.

**Where:**

- https://www.greensand.ai/: answered 200 itself

## Items expected open

- `SITE-31-cb1c16b4` https://www.greensand.ai: answers 200 itself, not sending visitors to https://greensand.ai (since 2026-12-20)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
