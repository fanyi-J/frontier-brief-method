# Frontier Brief V3.6: From public signals to a daily technology briefing

A reusable editorial workflow for following frontier technology and finding teams worth investigating. Start with a browser, an RSS reader, and Markdown, with no API keys. This repository contains a method, templates, and fictional examples, not a crawler, a private subscription list, or a delivery configuration. [中文说明](README.zh-CN.md)

## Start manually

1. Write down the concrete questions worth following: which model changes what you can do, where robots work beyond a demo, or what actually reached orbit?
2. Build a balanced source mix: practitioners, independent evaluators, official artifacts, and sources in commonly missed regions and languages. Record them in the [source registry](templates/source-registry.csv).
3. Run all three passes below. Verify every candidate before deciding where it belongs. Use the [issue template](templates/issue.md) and [fictional example](examples/briefing.md). Include every substantiated development worth reporting; never force a quota, minimum, or maximum.

## Follow people and official programs

- **X tiers:** Read all available entries in both `tier1` (core) and `tier2` (watch) every day. Tier 2 is an evidence filter, not an opt-out. Check material releases, independent leaderboard reversals, important strategy shifts, and substantive rebuttals against the originals, then put qualifying items in either section. Skip reposts without new information and commentary without substance. Use official blogs, papers, release notes, and the recorded fallbacks when X access fails; disclose any coverage gap.
- **Discovery, not blanket following:** Sample people by their original work and use public Following lists only where available. Not using X is fine: start with official non-social feeds, conference papers, and repository releases.
- **Official founder interviews:** Follow programs such as YC's [Lightcone](https://www.ycombinator.com/library/carousel/Lightcone%20Podcast), not Garry Tan's or other investors' personal accounts in `tier2`. Only include a concrete reusable method or a team worth checking. Skip generic advice, grand predictions without evidence, and recruitment promos. Separate founder self-report (`team_claim`), investor/host opinion (`investor_commentary`), and independently verified use or delivery (`independent_test` or `buyer_or_regulator`). If buyer evidence is absent, say so. Deduplicate the full episode and its clips by program + episode + core method or milestone, across the official site, YouTube, and podcast platforms.

## Run three passes

| Pass | What to check |
| --- | --- |
| 1. Major changes | Check domestic and international primary releases: new models, speech and real-time audio, image/video/3D and other multimodal releases, open weights, and major tool changes such as renames, rewrites, and architecture switches. Include substantive work outside software. |
| 2. People and debate | Scan both X tiers end to end and check author blogs and original talks. Capture material disagreements and link both sides when a peer makes a substantive rebuttal. |
| 3. Blind spots | Independently check the same release categories across regions and languages, including Chinese and regional primary sources. Check official founder interviews and verify promising teams against product artifacts, independent tests, or buyers. |

Use 24–72 hours as a discovery guide, not an excuse to make a recap sound new. Record both `event_date` and `source_date`. Use stable `entity + milestone` keys in the [event ledger](templates/event-ledger.csv); do not deduplicate by URL. Mark `first_release`, `open_weights`, `leaderboard_shift`, or `resurfaced_study` where applicable. If an old study resurfaces, only report a distinct increment such as new weights, code, replication, or a correction. Name the increment and date it separately; without it, skip. Do not conflate a benchmark maker's new result with the model's original release.

## Write so the reader can judge

- **Deep dives:** Use *What changed* / *How we know* / *What remains open* for material shifts, breakthroughs, and substantive debates. State who made or verified each claim and link to the exact artifact. If a peer disputes a key claim with evidence, put both sides and their source links together.
- **High-signal flashes:** Include all other verified, valuable increments, two sentences plus a direct primary link each. Explain what changed, why it matters or what the evidence does not yet show. Group releases and tool shifts separately from people, debates, and verified leads. No forced quotas in either layer.
- **Optional radar:** Capture a new team or method with its source, evidence boundary, and next verification step. Funding is not deployment; a pilot is not repeat use. Customer confirmation of a pilot is not confirmation of every metric.

## Automate only after a manual run works

Use [SETUP.md](SETUP.md) for optional automation, the schema, freshness checks, fallbacks, and drafting guidance. Publish a plain source status line with failures and any workarounds. Never save or share private profiles, private source lists, collector source code, credentials, local paths, or personal schedule or delivery details in this public repository.

## Review and improve

Twice a week, rotate a deeper look at a familiar direction and an unfamiliar but promising one. Name the lab or company responsible and separate partner roles. Periodically compare three consecutive issues against an independent list for the same 72-hour window, built before looking at the published picks. Distinguish access gaps from editorial misses. Keep changes and rollback conditions in the [rule log](templates/rule-changelog.md).

[MIT License](LICENSE). Corrections, documentation improvements, and focused pull requests are welcome.
