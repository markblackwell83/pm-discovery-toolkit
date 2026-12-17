# Persona review: Rep-first coaching

**Date:** 2026-12-17
**Requirements reviewed:** [requirements-2026-12-17-rep-first-coaching.md](requirements-2026-12-17-rep-first-coaching.md)
**Source of the feature:** market gap, Gap A in [market-analysis-2026-12-17.md](market-analysis-2026-12-17.md)

> All persona reactions are simulated. They are a rehearsal for real customer conversations, not evidence. Confirm every finding with real users before treating it as settled.

---

## Impact areas and reviewers

**Impact areas identified:** `field-coaching`, `individual-scoring`, `training`, `data-protection`, `access-control`, `integrations`, `commercial-value`, `analytics-validation`

**Reviewed by (7):**

| Persona | Why selected |
|---|---|
| Jordan Clarke, rep and works council advisor | The analysed user, and the main user of Stories 1–2. Her view on whether this survives a works council. |
| Rachel Okafor, regional sales manager | Loses default individual visibility and gains rep-shared moments |
| Dr Anja Becker, DPO | Gatekeeper for employee personal data. Story 4 is written for her DPIA. |
| Daniel Osei, field training manager | Story 3 and the before-and-after measurement are written for him |
| Helen Marsh, economic buyer | Owns the renewal. Tests whether evidence without individual scores is enough. |
| Dr Elena Rossi, analytics lead | Judges whether the behaviour-change and outcome metrics hold up |
| Marcus Webb, commercial technology director | Owns Vault CRM, where Story 2 embeds a panel and Story 5 lands an export |

**Left out:**
- **Dr Sarah Chen (MSL)** and **Dr Tomasz Kowalski (Head of Field Medical):** medical coaching is out of scope.
- **Kevin Brennan (US director):** the US consent model is out of scope. He should review in a later US pass.
- **Dr Priya Nair (HCP):** the feature captures nothing new, and HCP data is redacted. *Note:* Anja raised HCP data-subject rights as a gap, so Priya may be worth adding next time.
- **Sophie Laurent (brand lead):** no market or brand themes are involved.

## Verdict matrix

| Story | Jordan | Rachel | Anja | Daniel | Helen | Elena | Marcus |
|---|---|---|---|---|---|---|---|
| 1. Private feedback for the rep | support | support | concerns | support | concerns | concerns | concerns |
| 2. Rep chooses what to share (Vault panel) | concerns | concerns | concerns | concerns | support | support | **blocker** |
| 3. Team skill themes, no league table | concerns | concerns | concerns | concerns | support | concerns | support |
| 4. Per-market policy, enforced | concerns* | support | concerns | support | support | concerns | concerns |
| 5. Evidence for the buyer | concerns | concerns | concerns | concerns | **blocker** | **blocker** | support |

\* Jordan: "it becomes a **blocker** if works council approval is optional."

**Overall:** the principle of putting the rep first is strongly supported. Nobody objects to the core design, and Story 1 has no concerns about its direction. The blockers are about **evidence** (Story 5) and **integration ownership** (Story 2), not about privacy. The privacy concerns are about leaks around the edges: support access, usage telemetry, per-rep trajectories and small groups.

## Themes across personas

1. **Too few calls behind the feedback** (Jordan, Rachel, Daniel, Helen, Elena). Face-to-face calls are out of scope, so feedback and themes rest on roughly a quarter to a fifth of field activity. Rachel calls it the single biggest risk: "the first rep who says 'that's not how I actually sell' is right." Small teams, small cohorts and "not accurate" exclusions shrink the sample further.
2. **Individual data by the back door** (Anja, Jordan, Rachel). Reporting "share of reps who opened feedback" and "change in targeted skills" means storing per-rep telemetry and trajectories. Anja: "If that data exists, it can be requested, subpoenaed or switched on later." Rachel sees team-level usage as "a usage league table for managers".
3. **Protections are settings, not guarantees** (Jordan, Anja). The approvers are only "for example", the minimum group size is configurable, and the open question about a manager-visible mode tells both of them that someone already wants surveillance. Jordan: "If the product can be switched into surveillance mode, the works council will assume one day it will be."
4. **Methodology and model drift** (Elena, Daniel, Helen). The "confidence indicator" is undefined, there is no comparison group, and records carry no model version. A retrained model or a reconfigured skills framework would show up as "improvement".
5. **The support-staff back door and audit access** (Jordan, Anja, Marcus). "Support staff with a logged support case" is unexplained. Nobody can query an audit trail, and the rep can't see who accessed their calls.
6. **Small groups make people identifiable** (Jordan, Anja, Daniel, Rachel). A group of five is small enough for excerpts and phrasing to identify a rep. Yet the same threshold will suppress Daniel's induction cohorts and Rachel's filtered views.
7. **Integration is unspecified** (Marcus, Helen, Rachel). "Embedded panel with no separate sign-in" has no extension mechanism, owner, SSO/SCIM or release-testing commitment, and nothing says where reps open their feedback.
8. **Model training on customer data** (Anja). "Fed into model-quality review" reads as training on transcripts. Without a contractual opt-out, she says no.

## Conflicts and recommended handling

| # | Conflict | Recommendation |
|---|---|---|
| C1 | **Elena wants joinable keys** (territory, account) to link coaching to outcomes. **Jordan and Anja** see team aggregates joined with sales data as "how a league table comes back". | Allow pseudonymous **territory or team** keys only for groups above the market's minimum size, and never rep keys. Run outcome joins under a governed analysis agreement that the DPO approves per market. Where possible, ADVANCE AI runs the join and returns only aggregate results. |
| C2 | **Helen wants evidence by renewal** and visible adoption. **Jordan and Rachel** see per-rep and per-team usage tracking as monitoring. | Report usage at **market level only**. Hold per-rep usage events only in aggregate counters, never as a per-rep record anyone can query. For the renewal, offer a **retrospective baseline from historical Teams calls** in the three live markets, subject to the existing DPIA. |
| C3 | **Daniel and Helen want a configurable skills framework** (to match the curriculum and the French managers). **Elena** needs it fixed for comparisons and benchmarks. | Use a **fixed, versioned core framework** plus a customer mapping layer (curriculum labels, extra local skills). Benchmarks and validation use the core skills only. |
| C4 | **Daniel's cohorts are 4–6 people.** **Anja and Jordan** want a floor of at least 5 that can't be lowered. | Keep the floor. Let Daniel **pool cohorts** across intakes or time windows to reach the minimum, and show "pool with another cohort" rather than an exception. |
| C5 | **Daniel wants anonymised excerpts** for roleplay. **Anja** wants excerpts off by default in small groups. | Turn excerpts in aggregate views **off by default per market**. Add an opt-in for reps to **contribute** a moment to a training library, which is consent-based, redacted and revocable. |
| C6 | **Rachel wants a first-line manager voice** in policy changes. **Jordan wants the works council** to be a mandatory approver. | Make approvers part of the market's policy template: the **works council is mandatory where a works agreement exists**. In markets without one (for example the UK), use the DPO plus an employee representative, with an optional manager representative. |

## Blockers

**Story 5: Helen Marsh (economic buyer)**
> "Share of reps who opened feedback and skill change in later calls are activity and behaviour, not outcomes. My VP will ask 'and what happened next?' Coaching also has to be live for a full quarter before I see anything, and my renewal is next quarter. As written, I walk into that meeting with nothing."

**Story 5: Dr Elena Rossi (analytics lead)**
> "A market-and-team aggregate export with no stable identifiers can't be joined to IQVIA prescription data or Vault activity at account level... Without that, metric 4 is a promise I can't keep."

**Story 2: Marcus Webb (commercial technology director)**
> "'Embedded panel with no separate sign-in' is one sentence, and it's months of work for my team. Which mechanism is it: MyInsights, a Vault CRM extension, an iframe? Who builds it, who maintains it, and what happens after the next Vault release?"

**Conditional, Story 4: Jordan Clarke (rep and works council advisor)**
> "In Germany it can't be an example. The works council has to be a mandatory approver for any change, or it's a promise again."

## Other notable points

- **Compliance flags** (Daniel): if the model spots a possible ABPI or HWG Code breach, who sees it? If coaching data becomes disciplinary, "the whole 'fair feedback' promise collapses."
- **Withdrawn shares and screenshots** (Anja, Jordan): withdrawal can't take back what a manager has already copied, so the purpose limit has to be contractual and labelled in the product.
- **Retention of shared moments** isn't specified (Jordan). Tightening the retention or access policy must apply to data already held, not only to future calls (Anja).
- **A draft call note** would drive daily use better than any target (Jordan: "you'd get your 60% without anyone pushing"). This is out of scope, but it is a strong adoption idea.
- **Pricing** (Helen): per-seat pricing combined with adoption she can't see is exactly her "pricing that rises with seats while usage stays flat" fear.
- **Fate of the APEX score and the national league table** (Rachel, Helen, Elena): if head office can still circulate individual APEX scores, reps won't trust anything else in the package.
- **German and Swiss German quality** (Jordan, Elena): has transcription and skill tagging been validated by language?

---

Outcome: closed without changes on 2026-12-17.
