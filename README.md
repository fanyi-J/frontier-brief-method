# Frontier Brief: From Public Signals to a Daily Technology Briefing

Follow a few frontier technology questions closely, catch substantive work outside your usual feeds, and publish a short note whose claims any reader can verify. This repository is a reusable editorial workflow with starter templates — not a turnkey crawler or a list of private subscriptions. [中文说明](README.zh-CN.md)

## What is in this repository (and what is not)

| Layer | Status in this repo | Purpose |
| :--- | :--- | :--- |
| **No-key manual workflow** | Included (`README.md`, `templates/`) | Start with a browser, feed reader, and Markdown folder; zero API keys required. |
| **Personal automation blueprint** | Documented (`SETUP.md`) | Describes how I run a personal macOS setup (tiered X Lists + open RSS + scheduled collector/editor handoff); omits private accounts, scripts, local paths, and credentials. |
| **Optional search APIs** | Documented (`SETUP.md`) | Optional discovery helpers (e.g., Tavily, AnySearch); not required dependencies and never used as primary evidence. |
| **Sample issue & CSV rows** | Fictional (`examples/briefing.md`, `templates/*.csv`) | Synthetic writing and schema examples showing how to label evidence and caveats. |

## Start in 20 minutes

1. **Pick 3–5 concrete questions** you actually want answered each morning. Example: *How reliable are agent evaluations? Where are robots working beyond demos? What reached orbit? Which quantum milestones are error-corrected? What did a BCI study actually measure?*
2. **Build a balanced starter source mix** for each theme: 1 explainer, 2 builders/testers, 1 independent evaluator, plus at least 1 official non-social source (lab blog, paper feed, repo, or regulatory filing) and sources in underrepresented regions/languages.
3. **Populate [templates/source-registry.csv](templates/source-registry.csv)** (field definitions are in [SETUP.md](SETUP.md#csv-field-reference)). Run the three passes manually and pick 3–4 items with a real change. If fewer clear the bar, publish fewer.
4. **Draft one short issue** using [templates/issue.md](templates/issue.md). Check every claim, date, and link against the primary source using the pre-send checklist at the bottom of [templates/issue.md](templates/issue.md). See [examples/briefing.md](examples/briefing.md) for a fictional example of cautious wording.

## Find people through X, then verify their work

> **Prerequisite:** Viewing X's **Following** list currently requires a signed-in X account. If you prefer not to use X, skip straight to official lab blogs, RSS feeds, arXiv/conference proceedings, and public GitHub releases.

Start with a researcher, engineer, conference organizer, or independent evaluator whose judgment you already trust. Open their public **Following** list and sample deliberately rather than scrolling indefinitely:

- **Sampling stop rule:** Inspect **10–15 accounts** across different labs and roles that have posted original papers, reproducible experiments, releases, or substantive critiques in the **past 30 days**. Put candidates into `templates/source-registry.csv` first; do not auto-follow everything.
- **Separate tiers with [X Lists](https://help.x.com/en/using-x/x-lists):**
  - **`tier1` (core):** Scan daily for genuinely new claims, informed disagreements, and original artifacts. A trusted account can still be wrong or silent.
  - **`tier2` (watchlist):** Include only substantial releases, new measurements, strategic shifts, or leads verified independently. Skip repost-only chatter.
- **Keep non-X primary feeds (`official_rss` / `publisher`):** Prefer official lab feeds, papers, code repositories, mission operators, and regulatory registries so X outages or blind spots never stall your issue.

## Run three passes, not one feed scroll

| Pass | Where to look | What to keep |
| :--- | :--- | :--- |
| **1. Major changes** | Official publishers, primary releases, research institutions, filing systems | New results or decisions with real technical or market effects |
| **2. People and debate** | `tier1` / `tier2` X Lists, author blogs, official talks, interview transcripts | A specific argument, what supports it, and where informed people disagree |
| **3. Blind spots** | Independent topic/region searches, university labs, local industry reports traced back to source, public repos | Substantive work missed by Passes 1–2 (e.g., deliberately check Chinese-language primary sources if tracking China) |

- **Discovery window & timestamps:** Use a 24–72 hour window as a guide. Record both `event_date` and `source_date` — a new article summarizing an old release is not a new release.
- **Deduplication:** Deduplicate by **`entity + milestone`** in [templates/event-ledger.csv](templates/event-ledger.csv), never by URL. Reopen a recorded milestone only for a real new measurement, deployment, correction, or reversal.
- **Twice-weekly deeper dives:** Rotate one familiar direction and one unfamiliar but promising direction. Identify the exact company or lab responsible (especially when a university, hospital, and commercial partner are all cited).

## Write so the reader can judge for themselves

Start with a 2–3 line **At a glance** orientation. For each item, use the same three-part structure as [templates/issue.md](templates/issue.md) and [examples/briefing.md](examples/briefing.md):

1. **What changed** — Plain-language description of the new development.
2. **How we know** — Exact primary source, date, and evidence type (`team_claim`, `independent_test`, or `buyer_or_regulator`). Link to the exact paper, release, filing, or repo, not a homepage.
3. **What remains open** — What is still unproven, plus the concrete next signal that would confirm or reverse it.

Distinguish claims **claim by claim**: funding is not deployment; a pilot is not repeat production use; registration is not clinical efficacy. Social posts and search snippets are leads until the primary source supports the exact wording.

## Automate only after your manual run works

My personal setup uses two tiered X Lists, several public RSS feeds, a scheduled macOS collection job (10 minutes before drafting, with an explicit timezone), and an editorial step that checks the snapshot health, searches independently, and archives the final Markdown.

See [SETUP.md](SETUP.md) for the no-key route, CSV schema, source-failure fallbacks, optional search APIs, scheduled handoff format, and an optional AI drafting prompt. Before publishing any issue, run the pre-send checklist inside [templates/issue.md](templates/issue.md).

## Review and improve

Track primary-link coverage, duplicates, time spent, missed sectors, evidence corrections, and fallback runs. Periodically compare three consecutive issues against an independent 72-hour candidate list (built before peeking at your own picks) to separate substantive misses from editorial judgment calls.

Log every rule adjustment and its rollback condition in [templates/rule-changelog.md](templates/rule-changelog.md). A failed source is a coverage gap, not automatically a bad source.

## License & maintenance

Released under the [MIT License](LICENSE).

*Maintenance note: Shared from my personal workflow as-is. Bug reports, clarifications, and small PRs are welcome; feature requests outside the core editorial workflow may not be prioritized.*
