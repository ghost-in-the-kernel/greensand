<!-- Filed by Suite Builder: a site finding. To close it yourself, move this file to bugs/closed/. -->
# SITE-29: The site's security.txt names no contact: unconfirmed (what every free site checker reports)

Filed from the crawl of 2026-12-20, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell (RFC 9116); without it they may not report it, or report it publicly.

**Likely fix:** Publish /.well-known/security.txt with a Contact line (an email address or a form) and an Expires line.

**Where:**

- https://greensand.ai/.well-known/security.txt: answers, with no Contact line

## Items expected open

- `SITE-29-8802ab17` security.txt: answers 200, with no Contact line (since 2026-12-20)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
