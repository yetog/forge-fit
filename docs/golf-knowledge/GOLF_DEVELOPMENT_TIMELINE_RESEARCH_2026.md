# Golf Development Timeline — Research & Knowledge Architecture (2026)

**Status:** Research draft · created 2026-12-18 · updated after a second source pass. Read [the session-level conversation re-audit](GOLF_CONVERSATION_MILESTONES_REAUDIT_2026.md) before treating monthly summaries as complete.  
**Purpose:** Give ForgeFit Golf a dated, evidence-aware learning history that can later become an interactive timeline. **Not an app implementation, handicap certification or technical diagnosis.**

> **Privacy boundary:** This repository is public. The previously approved rule is to keep personal scores, handicap estimates, original chat exports, individual swing metrics, images, fitting sheets, coach notes and videos in **private user records**. This file records the learning milestones and the structure required to connect them to private data; it deliberately does not publish the player's detailed scorecard history.

## 1. What the conversation audit establishes

**Correction from the user, December 18:** April 2026 marks the beginning of serious golf study **because lessons began and personal clubs were acquired**. The earlier timeline omitted several dated sessions and breakthroughs. The companion re-audit contains separate checkpoints for April 11, April 13, April 23, June 25, September 3/5/6, October 19/25, and November 14/24–26, while retaining source limitations. This summary must not erase those events.

This chronology combines the current conversation, earlier conversation-index summaries and the existing `docs/golf-knowledge/` audit. **It is not a complete line-by-line export of every chat**, and exact dates for individual practice sessions should be confirmed against their original records before they become canonical.

| Period | Learning milestone | How this changes the training history | Confidence and source |
|---|---|---|---|
| **April 2026** | Started taking golf seriously; initial formal instruction and range work focused on grip, setup, basic contact, partial swings, wedges and shorter irons. | Set `journey_started`, create original swing baseline with *unknown official handicap*. | Player-reported, dated prior conversation; knowledge audit C-01 |
| **May 2026** | Practiced regularly on a simulator, reviewed swings and explored the gap between casual scoring and rules-consistent play. | Create separate **casual round**, **practice session**, and **handicap-estimate** records. Don't equate them. | Earlier conversation retrieval; originals and round cards pending |
| **September 2026** | Shifted from casual practice to a learning syllabus: grip → alignment → repeatability → contact → direction → distance. Started framing practice as controlled experiments. | Add learning objectives, skill taxonomy, hypothesis/test/result journal and cue history. | Prior Sept 3 discussions; knowledge audit C-02/C-03 |
| **September 2026** | Documented a detailed 12-step pre-shot routine and short-session wedge practice. | Store entire personal routine with version history; distinguish *mental checklist* from coach-approved technique. | Historical chat excerpts; C-04; verbatim source still pending |
| **September–October 2026** | Tracking long-club ball flight and simulator metrics; rightward curvature and out-to-in path were recurring discussion topics. | Add per-club, shot-level **measured vs self-reported** provenance, with equipment/lie/target conditions. | Conversation excerpts; unverified original launch-monitor attachments |
| **October 2026** | Proposed a visual model of different club swing planes using tilted hoop/semicircle axes. | Create a conceptual teaching asset, separate from observed personal 3D swing geometry. | Prior conversation C-06 |
| **November 2026** | Explored flexible 30-/60-minute training programs and structured improvement with practice sessions and feedback. | Connect missions to journal entries; don't treat completed drills as demonstrated mastery. | Conversation C-07 and existing V2 UX |
| **November 2026** | Fitting and coaching reflections highlighted variable address spacing, heel-biased impact and clean-vs-chunk inconsistency; proposed four remaining lesson themes. | Add coach-confirmation and paired successful/missed strike analysis. Causes remain hypotheses. | Recent player report; C-10/C-11 |
| **November 2026** | Corrected lesson sequence to swing analysis → approach/short game → irons → driver/woods/hybrid; stated amateur competition as a long-term goal. | Create goal roadmap with checkpoints and instructor sign-off. | Direct project conversation; C-12 |
| **December 2026** | Reconciled chats, source provenance, private coaching workflow and knowledge review; knowledge base merged into V2, then V2 into `main`. | Establish repeatable capture/review process; build timeline feature only after data design approval. | GitHub PR #17 and #18 |

### What is **not** yet known

- **Official first Handicap Index**: not verified; leave `null`, never infer it from a casual round or use an estimate as an official index.
- **Exact initial scorecard baseline**: there are earlier recollections and mixed scoring conditions; collect original round data privately.
- **Individual lesson dates and coach instructions**: some are recorded only as retrospective summaries.
- **Launch monitor telemetry**: historical measurements mentioned in conversation are not verified, timestamped, shot-matched records.
- **Club inventory, fitted specifications and current gapping**: recency and source matter; do not substitute maximum distance for typical carry.
- **Actual handicap trend over time**: cannot be graphed yet without eligible dated score records.

## 2. Timeline data model: **three linked but different histories**

**A. Player ability & scoring:** official Handicap Index events from GHIN/authorized records; separate informal estimate, recreational round score, and competition-eligible posted score. Include course, tees, rating/slope, rule compliance, holes played, and official/index source.

**B. Skill development:** dated observations, club-specific contact trends, start/curve/path/face *where measured*, drills, before/after samples, instructor validation, confidence and evidence links.

**C. Learning & decisions:** lessons, notes, swing cues, rejected or retired hypotheses, experiments, coach-assigned practice, goals and achieved milestones.

The app can later show these three tracks along one time axis without falsely implying each technical achievement automatically reduced the golfer's handicap.

## 3. Suggested Markdown / JSON record convention

```yaml
event_id: golf-2026-09-03-learning-method
event_date: "2026-09-03"              # or date_precision: month; don't fake exact dates
date_precision: day
event_type: learning_method          # score | handicap | lesson | practice | observation | fitting | goal | project
title: "Controlled swing experiments"
summary: "Baseline, change one factor, retest and journal the evidence."
source_type: conversation_summary    # original_transcript | instructor | hardware | user_report | inference
source_ref: "C-02"
source_verified: false
coach_confirmed: false
confidence: provisional
privacy: public_summary
related_clubs: []
related_skill_ids: [setup, strike_consistency]
measurement_ids: []                 # private references only
goal_ids: [repeatable_stock_swing]
next_verification: "Reopen original September discussion and identify exact prescribed experiment."
```

A real score or measurement event must have its own **private** document/DB record with exact instrument, granularity, units, date, course and source. **Unknown ≠ 0**; missing measurements remain null.

## 4. Handicap research and terminology (authoritative references)

- USGA: [WHS FAQ](https://www.usga.org/content/usga/home-page/handicapping/world-handicap-system/world-handicap-system-usga-golf-faqs.html) — initial Handicap Index requires 54 posted holes from eligible 9/18-hole rounds.
- USGA: [Plus Handicap Index](https://www.usga.org/content/usga/home-page/handicapping/roh/Content/rules/5%202c%20For%20Plus%20Handicap%20Index.htm) — **plus** (e.g. +2.0) means better than scratch, not a high beginner handicap.
- USGA: [What is a Handicap Index?](https://www.usga.org/content/usga/home-page/articles/2024/03/what_is_handicap_index.html) — index derives from scored rounds and relative difficulty; it is **not** 100 minus par nor the average of all raw gross scores.

**Data fields:** `handicap_value`, `handicap_kind` (`official_index` / `player_estimate` / `course_handicap` / `playing_handicap`), `verification_state`, `effective_date`, `official_source`, `round_refs[]`. Never use a plus sign for an ordinary 27–30 beginner estimate.

## 5. Goal tree / phases

| Goal | Initial status | Evidence for advancement |
|---|---|---|
| Build repeatable setup and center contact | Active | Comparable club-conditioned baseline and follow-up, with sample sizes |
| Control approach distance and chips | Planned instruction | Coach-approved carry/landing zone tasks in two sessions |
| Establish iron gapping and stock shot | Planned instruction | Typical carry dispersion using repeated valid observations |
| Build playable driver/wood/hybrid | Planned instruction | Direction, carry and safe miss pattern across repeated shots |
| Obtain/verify official handicap | **Not established in this audit** | Dated eligible scores and authorized Handicap Index |
| Complete scored rounds and enter novice/amateur event | Long-term goal | Handicap/eligibility, rules, realistic pace and course scoring baseline |

These are proposed checkpoints, not mandated benchmarks or claims of mastery.

## 6. Suggested private journal structure

```text
golf-private-records/
  player-profile.md
  timeline-events/2026-*.md
  rounds/                    # raw scoring and posting validity
  handicap/                  # official vs estimated
  sessions/                  # date, facility, clubs, shot counts, notes
  lessons/                   # exact instructor attribution and next assignment
  experiments/               # hypothesis, baseline, one change, retest
  measurements/              # hardware evidence and units
  media-manifest/            # private video/screenshot references and consent
```

Public ForgeFit documentation may link to **schema definitions** and anonymized teaching examples, never private object URLs.

## 7. Research to complete before integrating a timeline UI

**Session-level priority:** use [the milestone re-audit](GOLF_CONVERSATION_MILESTONES_REAUDIT_2026.md) as the chronology research companion. The broad month table above is only an orientation, not a complete historical record.

1. Obtain original conversation export or original dated threads for disambiguation; compare against recovered summaries.
2. Reconstruct first *real* handicap record from scorecard/GHIN history, rather than guessing from reported scores.
3. Tag recreational scores separately whenever mulligans/re-hits or shortened course conditions change eligibility.
4. Reconcile session notes, Justin's confirmed findings, equipment and media with stable IDs.
5. Build private event schema and import validator, then prototype a **three-lane timeline** with explicit source confidence.
6. Ask owner to approve the data storage and exposure plan before writing any app components.

**Implementation status:** Research-only Markdown. No timeline UI code, private records, production data migration or performance-derived coaching algorithm is authorized by this file.
