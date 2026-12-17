# Requirements: Rep-first coaching

**Source:** market gap (Gap A: "Rep-first coaching that changes behaviour and passes works councils")
**Based on:** [market-analysis-2026-12-17.md](market-analysis-2026-12-17.md)
**Date:** 2026-12-17

---

## The feature in one sentence

After each analysed call, the rep privately gets two or three specific coaching moments, each with a suggestion. The rep decides which moments to share with their manager. Managers, trainers and leaders see team-level skill themes above a minimum group size, never an individual league table. Each market's visibility rules are set to match its works agreement and enforced by the product.

## Why this opportunity

### Why Gap A over B and C

- **ADVANCE AI is well placed to win it.** It already analyses conversations, which the CRMs don't: "CRMs capture what happened; STEM and KAI score it" (market analysis, Gap A). Coaching is the step from analysis to behaviour change, which is a stated goal for this discovery cycle: "Turn the APEX score into something that changes field behaviour, not just a dashboard number" (`context/product.md`).
- **Competitors aren't doing it well yet.** Salesforce's Field Coaching Agent "is named but not described publicly". Quantified's coaching on real calls is new (launched 9 Jun 2026), and its roots are in roleplay. STEM AI's "anonymised-aggregate model for managers is a design precedent", but nobody publicly *leads* with a design that puts the rep first and holds up in front of a works council (market analysis, section 2 and Gap A).
- **Regulation favours it.** Draft Commission guidelines (May 2026) treat a training-analytics tool "that gives feedback only to the employee as not high-risk". Emotion recognition from biometric data such as voice, applied to employees at work, has been prohibited since Feb 2025 (market analysis, trend 3). A rep-first design can be built to the lower-risk side of that line from the start.
- **It leads to a measurable outcome.** Behaviour change in later calls, manager usage and approval by works councils in new markets can all be measured.
- **It unblocks revenue.** Halcyon's German rollout is paused pending a works agreement (`personas/jordan-clarke.md`). Helen Marsh would say no to "Another market rollout blocked for a year by data protection or a works council" (`personas/helen-marsh.md`).

Gap B (benchmark checked against outcomes) is complementary and is picked up in success metric 4. Gap C (medical) is out of scope here.

### Who has the problem

- **Jordan Clarke (rep, advises the works council):** "Tell me what I could do better. Don't just give me a number my manager sees before I do." She would say no to "Individual scores available to anyone involved in pay or performance decisions".
- **Rachel Okafor (regional sales manager):** "The APEX report tells me we're a 71. Great. What do I do with that on Tuesday?" Two of her reps were upset by a national league table, and "one nearly resigned".
- **Dr Anja Becker (DPO):** "If the score can be used to evaluate an employee, I have to treat it as a high-risk system, so let's design for that now." She would say no to "No way to switch off individual-level scoring for a market".
- **Daniel Osei (training manager):** wants "Aggregated skill gaps by team, region and product" and "No individual data unless the rep chooses to share it".
- **Helen Marsh (economic buyer):** "I can't take 'sentiment went up four points' to my VP. Up four points and what happened next?"

### Assumptions to validate

1. **Reps will act on private feedback.** The model relies on reps opening and using feedback that nobody else is watching. Usage could be low without manager pressure.
2. **Managers will accept losing default individual visibility.** The market analysis names the risk directly: "managers may see it as hiding the data they pay for". Rachel welcomes it. Helen's VP, who "likes that APEX gives one number per market", may not.
3. **Coaching moments can be specific and fair enough** that reps don't dismiss them. Most of Jordan's good conversations aren't on Teams, and Rachel's team are mostly face to face, so the sample may be thin.
4. **Works councils will accept a design that is enforced technically**, rather than one that relies only on contractual promises.
5. **Behaviour change can be measured from later calls** without that measurement itself becoming an individual score.

## User stories

### Story 1: Private, specific feedback for the rep, first
**Persona:** `personas/jordan-clarke.md`
**As** a specialty sales rep, **I want** to see two or three specific moments from each analysed call, each with a concrete suggestion and before anyone else can see them, **so that** I can improve without feeling judged by a number my manager sees first.

**Acceptance criteria**
- **Given** a call has been analysed, **when** the rep opens their feedback, **then** they see two or three moments. Each moment has a timestamp, the transcript excerpt, the skill it relates to (for example, open questions or objection handling) and one suggested alternative. No overall individual score is shown.
- **Given** the market's visibility mode is "rep-first", **when** a call is analysed, **then** no other user (including the manager, admins and ADVANCE AI support staff without a logged support case) can see that call's feedback, transcript or skill tags.
- **Given** the rep disagrees with a moment, **when** they mark it "not accurate" with an optional reason, **then** it is excluded from every aggregate and fed into model-quality review.
- **Edge case:** **Given** a call is too short or the transcript quality is too low to give reliable feedback, **when** analysis completes, **then** the rep sees "Not enough to give useful feedback on this call" rather than weak or generic moments.
- **Edge case:** **Given** the rep's speech shows stress or frustration, **when** feedback is generated, **then** nothing about the rep's emotions, mood or sentiment is inferred or shown. Feedback describes only observable conversational behaviour.

**Constraints:** no inference of employee emotion. The EU AI Act prohibits emotion recognition from biometric data such as voice at work, and this design goes further by excluding text-based inference about the rep as well, so feedback stays on observable behaviour; explainability (every moment links to the transcript it came from); retention per market policy (Story 4).

### Story 2: The rep chooses what to share with their manager
**Persona:** `personas/rachel-okafor.md` (with `personas/jordan-clarke.md`)
**As** a regional sales manager, **I want** my reps to be able to share chosen call moments with me ahead of a one-to-one, and to see them inside Vault CRM, **so that** I coach on real moments the rep has chosen to discuss, rather than a score from "the system".

**Acceptance criteria**
- **Given** a rep selects one or more moments and taps "Share with my manager", **when** they confirm, **then** only those moments (excerpt, skill and suggestion, and optionally the rep's own note) become visible to their direct line manager. Nothing else from that call is shared.
- **Given** a moment has been shared, **when** the rep withdraws it, **then** the manager loses access immediately. Withdrawal is logged, but the manager is not notified that something was withdrawn.
- **Given** Rachel opens a rep's record in Vault CRM, **when** shared moments exist, **then** she sees them in an embedded panel with no separate sign-in.
- **Edge case:** **Given** the rep's manager changes, **when** the new reporting line is synchronised, **then** previously shared moments are not visible to the new manager unless the rep shares them again.
- **Edge case:** **Given** a manager has received no shared moments, **when** they open the panel, **then** they see team-level themes (Story 3) and a prompt suggesting they ask their reps, but no indication of how many calls each rep has had analysed.

**Constraints:** no writes of individual coaching data to the CRM record itself (the panel displays from ADVANCE AI only); sharing must be voluntary, so there is no reminder or nudge to reps that their manager can see or trigger.

### Story 3: Team skill themes for managers and trainers, never a league table
**Persona:** `personas/daniel-osei.md` (also serves `personas/rachel-okafor.md`)
**As** a field training manager, **I want** aggregated skill strengths and gaps by team, region and product, with before-and-after comparison around a training programme, **so that** I can target training on real weaknesses and show whether it worked.

**Acceptance criteria**
- **Given** a team, region or product group has at least the minimum group size of reps (default 5, configurable upwards only) and at least the minimum number of analysed calls, **when** a manager or trainer opens skill themes, **then** they see the share of calls in which each skill was a strength or a gap, with anonymised example excerpts.
- **Given** Daniel defines a training intervention with a date and a cohort, **when** enough calls exist before and after, **then** he sees the change in each targeted skill for the cohort, with the sample size and a confidence indicator.
- **Given** any view, **when** it is rendered, **then** there is no ranking, sorting or comparison of individual reps, and no export containing rep identifiers.
- **Edge case:** **Given** a filter combination would bring the group below the minimum size (for example, one product in a small team), **when** it is selected, **then** results are suppressed with "Group too small to show".
- **Edge case:** **Given** an anonymised excerpt contains names, place names or other details that identify the rep or HCP, **when** it is prepared for display, **then** those are redacted, and any excerpt that can't be reliably redacted is not shown.

**Constraints:** minimum group size enforced server-side; HCP data redacted in excerpts; aggregates exclude moments marked "not accurate".

### Story 4: Per-market visibility policy, enforced and auditable
**Persona:** `personas/anja-becker.md`
**As** the Data Protection Officer, **I want** to set each market's visibility mode, minimum group size, retention and permitted purposes, and to have the product enforce them and log every access, **so that** I can document the processing in a DPIA and show the works council that what we agreed is technically enforced.

**Acceptance criteria**
- **Given** a market policy is set to "rep-first, aggregate only for managers", **when** any user outside the rep themselves requests individual-level data, **then** it is refused at the API level. This applies to customer admins too.
- **Given** a policy is changed, **when** it is saved, **then** two named roles must approve it (for example, the DPO and a works council delegate account), the change applies only to calls analysed after it takes effect, and the before and after state is logged.
- **Given** retention is set (for example, audio deleted 7 days after transcription, transcripts deleted after 90 days), **when** the period ends, **then** the data is deleted and the deletion is logged and can be reported.
- **Given** a DPO requests it, **when** they download the documentation pack, **then** it includes the data flow, subprocessors, data residency, the market's current policy, model description and limitations, and a template annex for a works agreement.
- **Edge case:** **Given** a rep asks for their data to be deleted, **when** the request is processed, **then** their calls, feedback and shared moments are deleted, and aggregates are recomputed or, if that isn't possible, the rep is confirmed as non-identifiable in them.

**Constraints:** GDPR purpose limitation and storage limitation; EU data residency; EU AI Act human oversight and logging if any mode allows evaluation of workers; German works council co-determination.

### Story 5: Evidence for the buyer without individual scores
**Persona:** `personas/helen-marsh.md`
**As** the Head of Customer Engagement Excellence, **I want** market-level evidence that coaching changes behaviour in calls, and how much it is used, **so that** I can defend the renewal and the rollout to more markets without reintroducing league tables.

**Acceptance criteria**
- **Given** coaching has been live in a market for at least one quarter, **when** Helen opens the impact view, **then** she sees, per market: the share of reps who opened feedback, the share of moments shared with managers, and the change in targeted skills across later calls, each with its sample size.
- **Given** the analytics team requests it, **when** the data lake export runs, **then** it contains these market and team aggregates (above the minimum group size) in a documented schema, with no rep identifiers.
- **Edge case:** **Given** a market has too little data, **when** Helen views it, **then** the measures are shown as "insufficient data", not as zero.

**Constraints:** aggregate only; explainable measures; consistent with each market's policy.

## One-page spec

**Problem.** APEX gives managers and leaders a number but not what to do about it. The way that number is shared has damaged trust: a national league table upset reps and pushed one to nearly resign. The same fear has paused the German rollout pending a works agreement. Meanwhile, CRM-native AI is making call capture and summaries a commodity, so ADVANCE AI needs a defensible reason to exist that leads to behaviour change.

**Proposed solution.** Coaching that puts the rep first. Each rep gets private, specific moments with suggestions. The rep decides what to share with their manager, and shared moments appear in Vault CRM. Managers and trainers get team-level skill themes with a minimum group size and before-and-after measurement around training. Each market has a technically enforced visibility policy with two-person approval for changes, configurable retention, an audit log and a documentation pack for the DPIA and works council. Nothing infers rep emotion, and no individual ranking exists anywhere in the product.

**Success metrics**

| # | Metric | Target (initial, to validate) | How measured |
|---|---|---|---|
| 1 | Reps who open their feedback at least once a fortnight | 60% after 3 months | Product analytics, aggregate per market |
| 2 | Calls with at least one moment shared with a manager | 20% after 3 months | Product analytics |
| 3 | Improvement in targeted skills across later calls | Measurable improvement in at least 2 skills per cohort within 2 quarters | Before-and-after cohort analysis, validated with the customer's insights team |
| 4 | Link between skill changes and an outcome the customer chooses (for example, HCP follow-up meeting rate) | Analysis plan agreed with one customer's insights team in the pilot | Joint analysis (connects to Gap B) |
| 5 | Works agreements signed in markets that were blocked | German works agreement for Halcyon within 6 months of release | Customer milestone |
| 6 | Managers opening coaching views before one-to-ones | 50% of managers monthly | Product analytics |

**Risks**
- Managers and leaders see it as reduced value ("hiding the data they pay for"), which hurts renewal.
- Reps don't use private feedback, so there is no behaviour change to show.
- Most calls are face to face and not captured, so the sample is too thin for credible feedback or aggregates.
- Small teams fall below the minimum group size, so managers see nothing useful.
- Measuring behaviour change could become an individual score by the back door.
- The rules on high-risk timing may change (the Digital Omnibus proposal), but the design should hold either way.

**Open questions**
- Should there be an optional mode where managers see individual feedback with the rep's consent, for markets without a works council? Or does offering it at all weaken the position in Germany?
- Which skills framework should be used: ADVANCE AI's own, or one the customer configures?
- How should face-to-face calls be included (rep-initiated recording, voice notes after the call), and what consent model does that need?
- Does the APEX score itself remain visible at market level, and how does it relate to the skill themes?
- Should the product integrate with roleplay tools (Quantified, PraxisPro) so that a gap leads to targeted practice?

**Out of scope**
- Medical (MSL) coaching and any medical data (Gap C).
- Individual scores, rankings or exports for performance or pay processes.
- Live, in-call prompts.
- Capture of face-to-face calls (a separate discovery).
- US consent model (to follow with Kevin Brennan's market).

## Revision history

### 2026-12-17: Persona review, closed without changes
- **Review:** [persona-review-2026-12-17-rep-first-coaching.md](persona-review-2026-12-17-rep-first-coaching.md) (Jordan Clarke, Rachel Okafor, Dr Anja Becker, Daniel Osei, Helen Marsh, Dr Elena Rossi, Marcus Webb)
- Reviewed by personas. No changes made.
- **Reason:** none given.
- **Proposed changes not applied** (available to pick up later):
  1. Fix protections where a works agreement exists: works council as mandatory approver, minimum group size can't be lowered, tightening applies to data already held, remove the manager-visible mode
  2. No per-rep usage records or skill trajectories that anyone but the rep can query; usage reported at market level only
  3. Rework Story 5: renewal evidence from past Teams calls, pseudonymous territory or team keys for outcome joins, and a new joint validation-study story
  4. Define the confidence indicator, minimum calls and comparison cohorts; stamp the model version on every record
  5. Vault CRM integration spec (mechanism, objects read, no writes, release testing, ownership and SLA), SSO and SCIM, where reps open feedback
  6. Support access approved by the customer and EU only; access log visible to the rep; audit trail the DPO can query
  7. Contractual clause: no model training on recordings, transcripts or flags without opt-in
  8. Excerpts in aggregate views off by default per market; reps can opt in to contribute moments to a roleplay library
  9. Reps can share with a trainer; "coaching only, not for performance or pay" label; retention for shared moments
  10. Trainer role and "training needs analysis" purpose; pooled cohorts below the minimum size
  11. Conversation starters for managers when nothing is shared; "no extra steps before a one-to-one" criterion
  12. Show the share of calls captured with every aggregate; set a date for the face-to-face capture discovery
  13. Skills framework: a fixed, versioned core plus a customer mapping layer
  14. Additions for the DPO: lawful basis per market, policies per country, named subprocessors, rep access and portability, retention by purpose, HCP rights, AI Act readiness pack
  15. New open questions: Code-breach flags, fate of the APEX score and league table, pricing, German and Swiss German validation
- **Interview guide:** [interview-guide-2026-12-17-rep-first-coaching.md](interview-guide-2026-12-17-rep-first-coaching.md), written by hand after the loop to plan real customer interviews.

### 2026-12-17: Correction
- Reworded the EU AI Act constraint. The Act prohibits workplace emotion recognition based on biometric data such as voice, not all inference of emotion. The design still excludes any inference of rep emotion.
