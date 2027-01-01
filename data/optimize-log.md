# Optimize-content log

Biweekly GSC + discovery passes. One paragraph per run: date, what moved, what changed, what's queued next.

## 2026-08-01 — NO_DATA (pipeline broken, queue untouched)

NO_DATA: `data/gsc/` holds only `.gitkeep`; no `*-patterns.csv` exists, so Parts B–D
could not run and the topic queue was left byte-for-byte unchanged.

Root cause (definitive): `.gitignore:6` = `data/gsc/*.csv` ignores every file the weekly
`gsc-patterns.yml` job writes. That job actually succeeds — the 2026-07-27 run log shows
"Wrote 16 cluster/type buckets to data/gsc/2026-07-24-patterns.csv" — but the next step,
`git add data/gsc/`, stages nothing (gitignored), so it prints "no new GSC data", exits 0,
and the run is GREEN. The scoreboard never reaches the repo. This has been silently true
since setup (both scheduled gsc-patterns runs, 07-20 and 07-27, hit the same no-op path),
which is why this log had no prior entries.

Fix (owner action, NOT taken here — out of this Routine's scope): narrow `.gitignore:6`
to exclude the committed outputs, e.g. replace `data/gsc/*.csv` with a rule that still
ignores the large raw pull but tracks the scoreboard — simplest is `!data/gsc/*-patterns.csv`
(and `!*-daily.csv` if wanted) after line 6, or drop the raw `data/gsc/YYYY-MM-DD.csv` write.
Then re-run the gsc-patterns workflow (workflow_dispatch) to backfill. Until then every
optimizer fire is a no-op.

Next action: fix `.gitignore`, dispatch `gsc-patterns.yml`, confirm a `*-patterns.csv` lands.

## 2026-08-15 — NO_DATA (still broken, 2nd optimizer no-op, queue untouched)

NO_DATA again: `data/gsc/` still holds only `.gitkeep`; no `*-patterns.csv` exists, so Parts
B–D did not run and the topic queue was left byte-for-byte unchanged. This is the second
consecutive optimizer fire (after 2026-08-01) that no-op'd for the same reason.

Nothing has changed since the 08-01 diagnosis. The root cause is still live:
`.gitignore:6` = `data/gsc/*.csv` matches the scoreboard the weekly `gsc-patterns.yml` job
writes (`git check-ignore` confirms `data/gsc/2026-07-24-patterns.csv` → ignored). The job
runs GREEN, `git add data/gsc/` stages nothing, prints "no new GSC data", exits 0 — so the
CSVs never land in the repo. `git log -- data/gsc/` shows no commit has ever touched it.

Owner action (still NOT taken, out of this Routine's scope): after `.gitignore:6` add
`!data/gsc/*-patterns.csv` (keep ignoring the raw daily pull), then dispatch
`gsc-patterns.yml` (workflow_dispatch) to backfill. Until that lands, every optimizer fire
stays a no-op — ~4 weeks and counting.

Next action: fix `.gitignore`, dispatch `gsc-patterns.yml`, confirm a `*-patterns.csv` commits.

## 2026-09-01 — brand-comparison WINNER (but 0 queue lines), 87% indexation warning

Scoreboard: 2026-08-28-patterns.csv vs 2026-08-21 delta available. WINNER type=**brand-comparison**
(pos 29.4, ipp 245.5, imp 491) and WINNER cluster=**saffron-extract** (pos 17.4, ipp 78.6, imp 393).
PROMISING: safety (pos 26.0), b-complex (pos 22.8, ipp 10). LAGGING types: pillar (pos 76, 208d),
dosage (pos 66.9, 21d), explainer (pos 64, 58d). Safety row is clean-filtered (2.0 ipp / 4 imp),
not the pre-08-18 bot-poisoned 106 ipp — no requeue trap.

Queue (88 lines, count unchanged, C3 OK): safety→P1 top, saffron-extract lines lifted within each
band, explainer→P3 bottom. NOTE the WINNER type has **zero** queue lines: no TYPE:brand-comparison
exists in the queue, and BRAND_COMPARISON_DEPTH=0 → BRAND_COMPARISON_LOW. The lever that would
capitalize on the top-performing type is empty; the generator's two brand-comparison slots/fire
will starve on the next fires. New brand-comparison targets need a human SERP check.

Indexation (pages 2026-08-28, 4d fresh, gate passed): 45/52 posts from the last 28d absent from the
GSC page rollup → LIKELY_UNINDEXED 45, INDEXATION_WARNING 87% → cadence scale gate says drop to 2 new
posts/fire. Match logic verified against raw page column (relative paths, no false positives).
CTR: 5 CTR_UNDERPERFORM, all anchors/root of /blog/saffron-extract-vs-affron/ (pos ~9-11, ~0.9% CTR)
— highest-leverage SERP-title/meta rewrites, report only. Agent retrieval: 207 imp, one page
(5-htp-serotonin-safety, 198 imp, pos 9.3) pulled into LLM retrieval uncited — GEO signal, no action.
Buy-intent + answer-box coverage both complete (0 missing). Discovery proposed 40 lines (queue not
low, left for human review; no append).

Next action: HUMAN — (1) SERP-check and add brand-comparison targets to the queue (winner type, 0 runway),
and (2) act on the 87% indexation warning: cut cadence to 2 new posts/fire per PUBLISHING-CADENCE.md
until the backlog indexes.

## 2026-09-15

Scoreboard: 2026-09-11-patterns.csv vs 2026-09-04 delta available. WINNER: cluster
**saffron-extract** (pos 18.6, ipp 78.0, imp 390) — the only WINNER, no WINNER type this cycle.
PROMISING: type duration, type safety (2.0 ipp/2 imp, clean-filtered not bot-poisoned), cluster
b-complex (pos 12.3, ipp 18.7). LAGGING: types pillar/dosage/explainer, cluster omega-3-fish-oil
(pos 69.6, newest post 2026-08-25 = 21d). NOTE: type **brand-comparison lost WINNER** — it fell
167.7→93.8 ipp and pos 32.6→30.3, landing just over the <30 line into NEUTRAL. It still has
**zero queue lines** (BRAND_COMPARISON_DEPTH=0 → BRAND_COMPARISON_LOW); two brand-comparison
slots/fire keep starving.

Queue (67 lines, down from 88 as the generator consumed ~21 in 2wk; count unchanged this run,
C3 OK): duration→P1 top, neutral (comparison/timing/interaction)→P2, explainer→P3 with the two
saffron-extract explainer lines lifted within the P3 band. PRIORITY is documentation only — file
order is the real lever.

Indexation (pages 2026-09-11, 4d fresh, gate passed): **72 of 45 posts from the last 28d absent**
from the GSC page rollup → LIKELY_UNINDEXED 72, INDEXATION_WARNING **160%** (up from 87% on 08-28)
→ cadence scale gate says drop to 2 new posts/fire. Backlog is growing faster than it indexes.
CTR: 6 CTR_UNDERPERFORM, all root+anchors of /blog/saffron-extract-vs-affron/ (pos ~8-14, ~0.6%)
— the winner is under-monetized at the SERP; highest-leverage title/meta rewrites, report-only.
Agent retrieval: 120 imp, one page (5-htp-serotonin-safety, 107 imp, pos 9.1) pulled into LLM
retrieval uncited — GEO signal, no action. Buy-intent + answer-box coverage both complete (0 missing).
Discovery proposed 40 lines (queue not low, left for human review; no append).

Next action: HUMAN — the 160% indexation warning is the priority: cut cadence to 2 new posts/fire
per PUBLISHING-CADENCE.md until the backlog indexes (volume is now actively hurting). Secondary:
SERP-check and add brand-comparison targets (still 0 runway on a type that just left WINNER).

## 2026-09-29

Scoreboard: 2026-09-25-patterns.csv vs 2026-09-18 delta available. WINNERS: type **brand-comparison**
(pos 21.3, ipp 109.2, imp 655 — RE-ENTERED WINNER, was NEUTRAL last cycle as pos crossed back under 30
from 26.8→21.3, ipp 98.3→109.2); cluster **saffron-extract** (pos 16.1, ipp 127.0, imp 381 — ipp jumped
+52.6 as page count fell 5→3); cluster **b-complex** (pos 12.8, ipp 28.2, imp 113). PROMISING: type
interaction (pos 24.9, ipp 16.0), cluster probiotic-gut-brain (pos 11.3, ipp 3.0). LAGGING: types
pillar/explainer/dosage; clusters omega-3-fish-oil (pos 66.4, newest 2026-08-25) and rhodiola-rosea
(pos 84.2, newest 2026-09-01). comparison/magnesium/vitamin-d3/l-theanine sit pos>=60 but escaped
LAGGING on the age gate (newest posts <21d).

Queue (46 lines, C3 OK, count unchanged): no brand-comparison OR interaction lines exist to promote, so
bands are neutral (comparison/timing)→P2 and explainer→P3 only. Within P2 the three b-complex timing
lines lifted to top; within P3 the two saffron-extract + four b-complex explainer lines lifted (winner
clusters). File order is the real lever; PRIORITY is documentation.

Indexation (pages 2026-09-25, 4d fresh, gate passed): **99 posts absent** from the GSC page rollup
(only 35 of 152 published URLs have any human impressions) → LIKELY_UNINDEXED 99, INDEXATION_WARNING
**220%** (up from 160% on 09-15, 87% on 08-28) → cadence scale gate says drop to 2 new posts/fire.
The backlog is indexing slower than it grows; three cycles of worsening. CTR: 7 CTR_UNDERPERFORM, all
root+anchors of /blog/saffron-extract-vs-affron/ (pos ~7.5-14.6, ~0-1.1%) plus /blog/shoden-vs-ksm-66/
(pos 11.2, 0%) — the saffron winner is under-monetized at the SERP; title/meta rewrites are highest
leverage, report-only. Agent retrieval: 52 imp/23 rows, one page (5-htp-serotonin-safety, 45 imp,
pos 8.7) pulled into LLM retrieval uncited — GEO signal, no action, correctly held out of rollups.
Buy-intent + answer-box coverage both complete (0 missing). Discovery proposed 40 lines (queue not low
at 46, left for human review; no append).

Next action: HUMAN — the 220% indexation warning is now three cycles worsening and is the priority: cut
cadence to 2 new posts/fire per PUBLISHING-CADENCE.md until the backlog indexes (raw volume is actively
hurting coverage). Secondary: SERP-check and add brand-comparison targets — the type just re-entered
WINNER yet still has 0 queue lines (BRAND_COMPARISON_LOW), so two slots/fire keep starving.

## 2026-10-01 — brand-comparison WINNER (0 queue lines), 227% indexation warning (4th worsening cycle)

WINNER: type brand-comparison (pos 21.3, ipp 109.2, imp 655); clusters saffron-extract (pos 16.1,
ipp 127.0, imp 381) and b-complex (pos 12.8, ipp 28.2, imp 113). PROMISING: type interaction
(pos 24.9, ipp 16.0), cluster probiotic-gut-brain (pos 11.3). LAGGING types: pillar/explainer/dosage.
comparison sits pos 69.8 but escaped LAGGING on the age gate (newest post 2d old).

Queue (43 lines, C3 OK, count unchanged, zero diff): no brand-comparison OR interaction lines exist to
promote, and the winner-cluster (saffron/b-complex) explainer lines already sit at the P3 band front, so
the mechanical reorder was a no-op. Bands: comparison/timing→P2, explainer→P3.

Indexation (pages 2026-09-25, 6d fresh, gate passed): **102 posts absent** from the GSC page rollup —
only 35 of 155 published URLs show any human impression, and unique indexed blog pages have declined
49→47→45→39→41→40→35 over seven weekly snapshots while the catalog grew. LIKELY_UNINDEXED 102,
INDEXATION_WARNING **227%** (up from 220% on 09-25, 160% on 09-15, 87% on 08-28) → cadence scale gate
says drop to 2 new posts/fire. Fourth consecutive worsening cycle; publishing volume is actively
shrinking indexed coverage. CTR: 7 CTR_UNDERPERFORM, all root+anchors of /blog/saffron-extract-vs-affron/
(pos 7.5-14.6, 0-1.1%) plus /blog/shoden-vs-ksm-66/ (pos 11.2, 0%) — the saffron winner is
under-monetized at the SERP; title/meta rewrites are highest leverage, report-only. Agent retrieval:
52 imp/23 rows, one page (5-htp-serotonin-safety, 45 imp, pos 8.7) pulled into LLM retrieval uncited —
GEO signal, no action, correctly held out of rollups. Buy-intent + answer-box both complete (0 missing).
Discovery proposed 40 lines (23 interaction, 11 dosage, 5 safety, 1 comparison — 0 brand-comparison);
queue not low at 43, so left for human review, no append.

Next action: HUMAN — the 227% indexation warning is now four cycles worsening and indexed coverage is
falling in absolute terms; cut cadence to 2 new posts/fire per PUBLISHING-CADENCE.md until the backlog
indexes. Secondary: brand-comparison is a WINNER type with 0 queue lines (BRAND_COMPARISON_LOW) and
discovery surfaced no brand-comparison targets — two slots/fire will keep starving until a human
SERP-checks and adds targets.

## 2026-10-15 — brand-comparison WINNER, queue topped up (7→19), indexed coverage still falling (5th cycle)

WINNER: type brand-comparison (pos 13.8, ipp 131.7, imp 790; strengthening from 124.3/15.7);
clusters saffron-extract (pos 12.3, ipp 149.7, imp 449) and b-complex (pos 11.3, ipp 37.2, imp 149).
PROMISING: type interaction (pos 13.2), clusters 5-htp (pos 26.9) + probiotic-gut-brain (pos 11.3).
LAGGING: types pillar (pos 72.9, 252d) + explainer (pos 63.7, 102d), cluster omega-3-fish-oil
(pos 61.9, 51d). magnesium-glycinate/l-theanine escaped LAGGING on the 21d age gate (newest 12d/16d).

Queue (C3 OK, 7 lines unchanged through reorder): 4 brand-comparison→P1 (b-complex + saffron winner
clusters front), 3 explainer→P3. QUEUE_LOW (<21) and BRAND_COMPARISON_LOW (4<14) both fired, so D4
appended 12 SERP-unvalidated P3 lines (7→19). Still 0 net-new brand-comparison targets from discovery.

Indexation (pages 2026-10-09, 6d fresh, gate passed): **72 LIKELY_UNINDEXED**, INDEXATION_WARNING
**450%** (absolute unindexed fell 102→72, but denominator is only 16 recent posts). The real signal:
distinct indexed blog slugs **40→35→32** over three snapshots — coverage still shrinking in absolute
terms, only 32 of 106 published posts indexed (~30%). 5th consecutive worsening cycle. CTR: 8
CTR_UNDERPERFORM, all saffron-extract-vs-affron root+anchors (pos 6.8-11.5, 0-1.2%) plus shoden-vs-ksm-66
and silexan-vs-lavender-oil — SERP title/meta rewrites highest leverage, report-only. Agent retrieval:
12 imp/7 rows, no page >=10 (5-htp-serotonin-safety bot traffic correctly held out). Buy-intent +
answer-box both complete (0 missing).

Next action: HUMAN — indexation is ~30% and indexed blog coverage has fallen 40→35→32; this meets the
PUBLISHING-CADENCE.md **kill-switch** (<50% indexed), so cadence should drop to 2 new posts/fire. This
recommendation has now stood unactioned for 5 cycles while the cadence doc still says 4/fire. Scale gate
must NOT fire. Secondary: brand-comparison WINNER still starved (two slots/fire, no discovery targets);
needs a human SERP check to add brand-comparison lines.

## 2026-10-29

WINNER: type brand-comparison (pos 12.5, ipp 172.4, imp 862; +4.8 ipp WoW); clusters saffron-extract
(pos 9.3, ipp 168.0, imp 504), ashwagandha (pos 29.5, ipp 60.6, imp 424 — just inside the <30 gate),
b-complex (pos 9.3, ipp 48.3, imp 145). PROMISING: types interaction (pos 27.2), duration (14.8),
safety (9.0, imp 1 — bot filter holding, no inflation); cluster l-theanine (pos 24.0). LAGGING:
type pillar (pos 67.6, newest 266d) + cluster magnesium-glycinate (pos 62.8, newest 26d; it had escaped
last cycle, now over the 21d gate). comparison/omega-3/vitamin-d3/rhodiola all NEUTRAL.

Queue (C3 OK, 19 lines unchanged through reorder): 4 brand-comparison→P1 (b-complex, saffron, ashwa
winner clusters front; probiotic last), 7 interaction/safety→P1, 8 dosage/explainer→P2, no pillar lines
so no P3 band. QUEUE_LOW (19<21) and BRAND_COMPARISON_LOW (4<14) both fired → D4 appended 12
SERP-unvalidated P3 lines (19→31). FLAG for human: appended `b-complex-dosage-for-cattle` is a
mis-harvested autocomplete term (livestock, not human mood) — kill it on review. Still 0 net-new
brand-comparison targets from discovery; the pivot keeps starving.

Indexation (pages 2026-10-23, 6d fresh, gate passed): **85 LIKELY_UNINDEXED**, INDEXATION_WARNING fired
(denominator is 7 recent posts). Real figure: only **21 of 106 published posts indexed = ~20%**, and
distinct indexed blog slugs fell **32→27→24** over the last three snapshots — 6th straight worsening
cycle. Site impressions flat (1572→1580). CTR: 8 CTR_UNDERPERFORM, all saffron-extract-vs-affron
root+anchors (pos 5.9-9.0, 0-1.2%) plus shoden-vs-ksm-66 (10.6) and silexan-vs-lavender-oil (5.6) —
title/meta rewrites are the highest-leverage report-only lever. Agent retrieval: 14 imp/5 rows, none
>=10. Buy-intent + answer-box both complete (0 missing), refresh-queue untouched.

Next action: HUMAN — indexation ~20% is far under the PUBLISHING-CADENCE.md **kill-switch (<50% at 7d)**;
cadence must drop to **2 new posts/fire**, yet the doc still reads 4/fire. This has now stood unactioned
for 6 cycles while coverage shrinks 32→27→24. Scale gate (needs ≥70% indexed) must NOT fire. Secondary:
add human-SERP-checked brand-comparison lines — the two-per-fire WINNER shape has no runway.

## 2026-11-01

NOTE: no new GSC data since last run — newest patterns & pages are still 2026-10-23 (9d old, D1 gate
passes at <14d). The weekly gsc-patterns.yml output for ~10-30 never landed; the feed is stalled, so
every number below repeats the 2026-10-29 cycle. I only re-ran the mechanical reorder.

WINNER: type brand-comparison (pos 12.5, ipp 172.4, imp 862); clusters saffron-extract (9.3/168.0/504),
ashwagandha (29.5/60.6/424, just inside the <30 gate), b-complex (9.3/48.3/145). PROMISING: types
interaction (27.2), duration (14.8), safety (9.0, imp 1 — bot filter holding); cluster l-theanine (24.0).
LAGGING: type pillar (67.6, newest 2026-02-05) + cluster magnesium-glycinate (62.8, newest 2026-10-03).
comparison/omega-3(59.3)/vitamin-d3/rhodiola/lifestyle NEUTRAL.

Queue (C3 OK, 31 lines unchanged): 4 brand-comparison→P1 (b-complex/saffron/ashwa winner clusters
front, probiotic last); 14 interaction/safety→P1 (3 ashwa winner-cluster lines front); 13
dosage/explainer/comparison→P2; no pillar lines → no P3 band. The 12 SERP-unvalidated lines appended
last cycle re-sorted into P1/P2 by TYPE (angles still flag them unvalidated). QUEUE_DEPTH 31 (no
QUEUE_LOW). BRAND_COMPARISON_LOW fired (4<14) — the 2-of-3 WINNER slot still has no runway and discovery
proposed 0 new brand-comparison targets (needs human SERP check).

Indexation (pages 2026-10-23, gate passed): 85 LIKELY_UNINDEXED; INDEXATION_WARNING fired mechanically
(85 > 30% of 5 recent posts). Real figure unchanged: 21/106 published indexed ≈ 20%; distinct indexed
blog slugs still 32→27→24 across the last 3 snapshots. Below PUBLISHING-CADENCE.md kill-switch (<50%).
CTR: CTR_UNDERPERFORM on saffron-extract-vs-affron (root 1.2%@9.0 + 5 anchors 0%@5.9), shoden-vs-ksm-66
(0.76%@10.6), silexan-vs-lavender-oil (0%@5.6) — report-only title/meta leverage. Agent retrieval 14
imp/5 rows, none ≥10. Buy-intent + answer-box both 0 missing; refresh-queue untouched. DISCOVERY 40
proposed / 0 appended (left for human review).

Next action: HUMAN — two items. (1) The GSC feed is stalled (no file since 10-23); check
gsc-patterns.yml before the snapshot ages past the 14d D1 gate (~2026-11-06) and D1 blinds itself. (2)
Indexation ~20% has now stood below the kill-switch for 7 run-cycles with no cadence change; cadence
should be 2 new posts/fire, doc still reads 4. Scale gate (needs ≥70% indexed) must NOT fire. I cannot
touch cadence or post bodies by design — this needs a person.

## 2026-11-15

Patterns 2026-11-06 vs 10-30. WINNER types: brand-comparison (pos 14.6, ipp 206.0, imp 1030).
WINNER clusters: saffron-extract (7.7/168.3/505), ashwagandha (29.4/83.6/585), b-complex (14.9/84.2/337,
up from 50.5 ipp last week). PROMISING: safety type (6.5/2.0) + l-theanine cluster (6.3/1.5) — both tiny,
not bot-contaminated (agents feed clean, see below). No postType at pos≥60 → LAGGING band empty, no P3.

Queue (C3 OK, 31 lines, count unchanged): 4 brand-comparison→P1 top (b-complex/saffron/ashwa winner
clusters front, probiotic last); 1 safety→P1; 26 interaction/dosage/explainer/comparison→P2 (7 ashwa+
b-complex winner-cluster lines pulled to band front). Content fields untouched. BRAND_COMPARISON_DEPTH 4
→ BRAND_COMPARISON_LOW fired (4<14): the 2-of-3 WINNER slot has ~2 fires of runway; discovery proposed
0 brand-comparison targets. QUEUE_DEPTH 31, no QUEUE_LOW.

Indexation (pages 2026-11-06, 9d, gate passed — GSC feed recovered from the 10-23 stall). 82/106
LIKELY_UNINDEXED = 24/106 ≈ 22.6% indexed, holding the ~20% trend; distinct GSC-seen blog URLs 37 this
snapshot. Still far below the 50% kill-switch; Scale gate (needs ≥70%) must NOT fire. INDEXATION_WARNING
NOT fired: its denominator is posts-published-last-28d, which is **0** — publishing has halted since
2026-10-11 (35 days, no new posts), so the mechanical % is undefined and a new-post cadence cut is moot.

CTR_UNDERPERFORM (report-only, title/meta leverage): saffron-extract-vs-affron root 1.0%@7.5 + 5 anchors
0%@5.2, shoden-vs-ksm-66 0%@10.8, b-complex-vs-b1 0.8%@14.7 (8 total). Agent retrieval 16 imp/3 rows, all
MSKCC-authority bot queries, filter holding them out correctly, none ≥10 — no GEO action. Buy-intent and
answer-box both 0 missing; refresh-queue untouched. DISCOVERY 40 proposed / 0 appended (queue not low).

Next action: HUMAN — the generate Routine has produced nothing for 35 days (last post 2026-10-11, 0 in
last 28d). That is the live problem, bigger than queue order: check trig moodsupplement-generate is still
firing. Standing issues unchanged: indexation ~23% keeps the kill-switch engaged (should be 2 new/fire,
doc still reads 4) and BRAND_COMPARISON_LOW needs human-SERP-checked targets. I touch neither cadence nor
post bodies by design.

## 2026-11-29

Patterns 2026-11-20 (newest; delta vs 2026-11-13 available). WINNERS — types brand-comparison
(ipp 198.7, pos 16.2, imp 1192) and comparison (95.1, 28.4, 1141); clusters ashwagandha (105.9/27.5),
b-complex (192.8/15.8), saffron-extract (117.2/8.4), vitamin-d3 (78.0/25.8). PROMISING: safety (1 imp,
report-only), magnesium-glycinate (15.5@5.8), l-theanine, 5-htp. LAGGING: none — omega-3-fish-oil sits at
pos 59.2 (just under the 60 floor) so it stays NEUTRAL, not LAGGING. Notable deltas: comparison type
+14.9 ipp / -1.7 pos (improving), b-complex cluster +30.8 ipp, pillar +25.0 ipp; vitamin-d3 -51 ipp but
that is page-count dilution (1→2 pages), still a winner at pos 25.8.

QUEUE_REORDER 31 (count preserved). brand-comparison + the single comparison line → P1 top (winner-cluster
b-complex/saffron/ashwagandha ahead of probiotic + lavender-fine comparison); safety → P1 after winners;
all interaction/dosage/explainer → P2. Only PRIORITY + order changed, content fields untouched.
BRAND_COMPARISON_DEPTH 4 → BRAND_COMPARISON_LOW fired (4<14): the 2-of-3 winner slot has ~1 fire of
runway and discovery proposed 0 brand-comparison targets. QUEUE_DEPTH 31, no QUEUE_LOW.

Indexation (pages 2026-11-20, 9d, gate passed). 76/106 LIKELY_UNINDEXED ≈ 28% indexed — improved from
~23% last week (82 unindexed). INDEXATION_WARNING NOT fired: denominator is posts-published-last-28d = 0.
Publishing has been halted since 2026-10-11 (49 days, 0 new posts), so the cadence % is undefined and a
new-post cut is moot. CTR_UNDERPERFORM (report-only): 12 rows — b-complex-vs-b1 0.2%@12.6,
saffron-extract-vs-affron 0.9%@7.8 (+5 anchors @5.4), shoden-vs-ksm-66 1.1%@9.6, quatrefolic-vs-metafolin
anchors @5.7. Agent retrieval 3 rows / 7 imp, all MSKCC-authority bot queries, none ≥10, filter holding
(5-htp-serotonin-safety now 4 imp vs the old 210) — no GEO action. Buy-intent 0 missing, answer-box 0
missing; refresh-queue untouched. DISCOVERY 40 proposed / 0 appended (queue not low).

Next action: HUMAN — publishing still dead for 49 days (last post 2026-10-11). That is the live problem,
not queue order: check the generate Routine/trigger is firing. Standing: indexation ~28% keeps the
kill-switch zone, BRAND_COMPARISON_LOW needs human-SERP-checked targets. Cadence and post bodies untouched
by design.

## 2026-12-01 (patterns 2026-11-27, pages 2026-11-27 4d — freshness gate passed)
WINNERS: brand-comparison type (188.2 ipp @ pos 16.7, 1129 imp); clusters b-complex (202.8/17.9),
ashwagandha (97.2/29.1), saffron-extract (111.0/9.0), vitamin-d3 (85.0/29.4). PROMISING: magnesium-glycinate
(15.5@5.8), 5-htp (5.0@21.6), l-theanine (1.5@28.3) — all ipp<20. LAGGING: none (highest pos is
omega-3-fish-oil 59.2, under the 60 floor → NEUTRAL). Notable deltas: omega-3 +64 ipp (3→2 pages dilution),
b-complex +10 ipp, interaction pos 42.2→36.0; type,safety dropped out of patterns entirely this week.
QUEUE_REORDER 31 (count preserved, content fields untouched): 4 brand-comparison → P1 top (winner-cluster
b-complex/saffron/ashwagandha ahead of probiotic-gut-brain); everything else → P2 with ashwagandha/b-complex
winner-cluster lines pulled ahead of the lavender comparison+safety block.
Indexation: 78/106 LIKELY_UNINDEXED (~26% indexed) — flat vs last week's 76, trajectory 82→76→78.
INDEXATION_WARNING NOT fired: posts-published-last-28d = 0, so the ratio is undefined and a new-post cut is
moot. CTR_UNDERPERFORM (report-only): 10 rows — saffron-extract-vs-affron 0.9%@8.4 + 5 of its anchors @~5.7,
shoden-vs-ksm-66 1.2%@9.4, 3 quatrefolic-vs-metafolin anchors @5.9; b-complex-vs-b1 fell out of the gate
(pos 15.3>15) despite 0.2% CTR. Agent retrieval: 0 rows this week (filter holding; no GEO action). Buy-intent
0 missing, answer-box 0 missing → refresh-queue untouched. DISCOVERY 40 proposed / 0 appended (queue not low).
BRAND_COMPARISON_LOW fired (4<14): the 2-of-3 winner slot has ~1 fire of runway and discovery proposed 0
brand-comparison targets.
Next action: HUMAN — publishing dead 51 days (last post 2026-10-11). Queue order is tuned but irrelevant while
the generator is not firing; verify the content Routine/trigger. Secondary: brand-comparison depth needs
human-SERP-checked targets. Post bodies and cadence untouched by design.

## 2026-12-15 (patterns 2026-12-11 vs 2026-12-04 both present; pages 2026-12-11 4d — freshness gate passed)
WINNER: brand-comparison type (pos 18.3, ipp 131.0, 786 imp); clusters b-complex (26.6/142.8/571) and
saffron-extract (11.4/91.2/365). PROMISING: magnesium-glycinate cluster (pos 6.7, ipp 7.5 <20) — too few
pages, no queue effect. LAGGING: none (highest pos omega-3-fish-oil 56.3, under the 60 floor). Deltas w/w:
nearly every row lost ipp and worsened position (b-complex -54 ipp/+5.7 pos, brand-comparison -36 ipp,
comparison -16 ipp; only omega-3/dosage/interaction/rhodiola/duration improved position) — broad softening,
consistent with no fresh content landing.
QUEUE_REORDER 31 (count preserved, content fields untouched, no priorities changed): only the 3 b-complex
(winner-cluster) dosage lines pulled to the front of the P2 band; the 4 brand-comparison P1 lines unchanged.
The mechanical cluster rule also promoted the junk line "b complex dosage for cattle" — flag for human pruning
(this job cannot delete queue lines).
Indexation: 74/106 published posts absent from the GSC pages proxy. INDEXATION_WARNING did NOT fire:
posts-published-last-28d = 0, so the ratio is undefined and a new-post cadence cut is moot. ROOT CAUSE
unchanged from 2026-12-01: newest published post is 2026-10-11 — publishing now dead 65 days. The generator
Routine is not firing; queue order is tuned but unconsumed.
CTR_UNDERPERFORM (report-only, 6): 5 saffron-extract-vs-affron anchors @pos~6 0% + shoden-vs-ksm-66 pos 9.4 0%.
Title/meta rewrites, not body — not acted on. Agent retrieval: 3 rows / 14 imp, no page >=10 (filter holding,
no GEO action). Buy-intent 0 missing, answer-box 0 missing → refresh-queue untouched.
Depth: QUEUE_DEPTH 31 (no QUEUE_LOW). BRAND_COMPARISON_DEPTH 4 (<14) → BRAND_COMPARISON_LOW: the 2-of-3
brand-comparison slot will starve the moment publishing resumes; needs human SERP-checked targets.
DISCOVERY 40 proposed / 0 appended (queue not low) → data/discovery/2026-12-15-proposed-queue-lines.txt for review.
Next action: HUMAN — the content Routine has not published in 65 days (since 2026-10-11) and was already flagged
on 2026-12-01 at 51 days. This, not queue order, is why rankings are softening and ~70% of posts show no
impressions. Verify/restart the generator trigger, then feed in human-validated brand-comparison targets.

## 2026-12-29 (patterns 2026-12-25 vs 2026-12-18 both present; pages 2026-12-25 4d — freshness gate passed)
WINNER: brand-comparison type (pos 18.9, ipp 74.2, 371 imp) and saffron-extract cluster (pos 13.4, ipp 45.8,
183 imp) — both carry real human clicks (8 and 7), no bot signature. PROMISING: magnesium-glycinate cluster
(pos 9.9, ipp 3.0<20). LAGGING: none (top position omega-3-fish-oil 56.3 and pillar 59.5, both under the 60
floor). Deltas w/w: broad softening again — nearly every row lost ipp (omega-3 -96, brand-comparison -34,
b-complex -26, saffron -24) with positions ~flat; only dosage/rhodiola gained ipp. Consistent with no fresh
content landing.
QUEUE_REORDER 31 (count preserved, content fields untouched, no priorities changed): only reorder was pulling
the saffron-extract (winner-cluster) brand-comparison line ahead of b-complex at the top of the P1 band. P2
band unchanged (no winner-cluster lines in it).
Indexation: 79/106 LIKELY_UNINDEXED (~25% indexed), up from 74 (12-15)/78 (12-01). INDEXATION_WARNING did NOT
fire: posts-published-last-28d = 0, ratio undefined, new-post cut moot. CTR_UNDERPERFORM (report-only, 8): 5
are saffron-extract-vs-affron anchors (fragments of a page already converting at 4%@12.3, not title defects);
3 genuine standalone pages — shoden-vs-ksm-66 0%@9.6, /guides/anxiety/ 0%@10.5, quatrefolic-vs-metafolin
2.0%@10.9. Title/meta rewrites, not body — not acted on. Agent retrieval: 3 rows / 14 imp, no page >=10 (filter
holding, no GEO action). Buy-intent 0 missing, answer-box 0 missing → refresh-queue untouched.
Depth: QUEUE_DEPTH 31 (no QUEUE_LOW). BRAND_COMPARISON_DEPTH 4 (<14) → BRAND_COMPARISON_LOW. DISCOVERY 40
proposed / 0 appended (queue not low); the 40 proposals are 25 interaction/7 dosage/7 safety/1 timing and ZERO
brand-comparison, so discovery cannot refill the starving slot even if appended → data/discovery/
2026-12-29-proposed-queue-lines.txt for human review.
ROOT CAUSE unchanged and escalating: newest published post is 2026-10-11 — publishing now DEAD 79 days (was
flagged at 51d on 12-01 and 65d on 12-15, still unresolved). Queue order is tuned but unconsumed; this, not
ranking, is why ipp keeps softening and ~75% of posts show no impressions.
Next action: HUMAN — the content generator Routine/trigger has not fired in 79 days. Restart/verify it; queue
tuning is irrelevant until it publishes. Then feed human-SERP-checked brand-comparison targets (4 lines left,
discovery supplies none). Post bodies and cadence untouched by design.

## 2027-01-01 (patterns 2026-12-25 vs 2026-12-18 — UNCHANGED since 12-29 run; weekly gsc-patterns job has not written a newer file; pages 2026-12-25, 7d, freshness gate passed)
Scoreboard identical to the 2026-12-29 run (no new GSC snapshot landed), so classifications stand: WINNER =
brand-comparison type (pos 18.9, ipp 74.2, 371 imp, 8 real clicks) and saffron-extract cluster (pos 13.4, ipp
45.8, 183 imp, 7 clicks) — checked -agents.csv, no bot signature. PROMISING = magnesium-glycinate cluster
(pos 9.9, ipp 3.0). LAGGING = none (omega-3 56.3 / pillar 59.5 both under the 60 floor). Deltas w/w still soft.
QUEUE_REORDER 31: NO-OP this run — the target order (brand-comparison P1 band with winner-cluster saffron first,
then the NEUTRAL P2 band) already matches the file the 12-29 run committed. Count preserved 31→31, no content
fields touched, no priorities changed, file left byte-identical.
Indexation: 79/106 LIKELY_UNINDEXED (~25% indexed). INDEXATION_WARNING did NOT fire / undefined: posts-published-
last-28d = 0 (denominator 0), so the new-post cut is moot — this is a stale-post/holiday-week snapshot artifact,
not a new-post indexation failure. CTR_UNDERPERFORM (report-only): 3 genuine standalone pages — shoden-vs-ksm-66
0%@9.6, /guides/anxiety/ 0%@10.5, quatrefolic-vs-metafolin 2.0%@10.9 (saffron-vs-affron #anchors excluded as
passage fragments of a page already converting 4%@12.3). Agent retrieval: 3 rows / 14 imp, no page >=10 (filter
holding). Buy-intent 0 missing, answer-box 0 missing → refresh-queue.txt untouched.
Depth: QUEUE_DEPTH 31 (no QUEUE_LOW). BRAND_COMPARISON_DEPTH 4 (<14) → BRAND_COMPARISON_LOW. DISCOVERY 40 proposed
/ 0 appended (queue not low); proposals are interaction/dosage/safety/timing with ZERO brand-comparison and
include junk ag longtails ("b complex dosage for goats/cattle") → data/discovery/2027-01-01-proposed-queue-lines.txt
for human review, do NOT auto-append.
Neither the scale gate (needs >=70% indexed + impressions up; both false) nor the kill switch (triggers only while
publishing is RUNNING; it is not) fires mechanically — both are moot.
ROOT CAUSE, now 82 days and escalating (flagged 51d on 12-01, 65d on 12-15, 79d on 12-29, all unresolved): newest
published post is 2026-10-11, newest draft 2026-10-07, ZERO posts in the last 28d against a documented ~14/week
cadence. The content generator Routine (moodsupplement-generate, trig_01WwJ2NwCxg9ABveQqhJ5aK2) has not fired in
~3 months. Queue tuning is irrelevant until it publishes.
Next action: HUMAN — verify/restart the moodsupplement-generate trigger; nothing this job does matters until it
publishes again. Then hand-SERP-check brand-comparison targets (only 4 lines left; discovery supplies none).
