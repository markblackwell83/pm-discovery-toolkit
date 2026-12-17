# Persona review: CRM-neutral APEX benchmark

**Date:** 2026-12-17
**Requirements:** [requirements-2026-12-17-crm-neutral-apex-benchmark.md](requirements-2026-12-17-crm-neutral-apex-benchmark.md)
**Source of the feature:** market gap (Gap B in [market-analysis-2026-12-17.md](market-analysis-2026-12-17.md))
**Persona model:** sonnet

> Persona feedback is simulated from fictional persona files. Treat it as a way to prepare for real research, not as evidence.

## Reviewers

**Impact areas identified:** analytics-validation, commercial-value, integrations, data-protection, individual-scoring, access-control.

| Persona | Role | Why selected |
|---|---|---|
| Dr Elena Rossi | Head of Commercial Insights and Analytics, Corvane | Main user; Stories 1–4 are written for her |
| Helen Marsh | Head of Customer Engagement Excellence, Corvane | Economic buyer; Stories 4–5 |
| Marcus Webb | Director, Commercial Technology, Corvane | Gatekeeper for CRM panel and data lake feed |
| Dr Anja Becker | DPO Europe, Halcyon | Gatekeeper for call-level data, pseudonymised IDs and AI Act risk |
| Jordan Clarke | Specialty Sales Rep, Halcyon (DACH) | **Added by missed-reviewer check:** rep identifiers in a feed joinable to prescriptions could reach "anyone involved in pay or performance decisions" |
| Rachel Okafor | Regional Sales Manager, Halcyon (UK) | **Added by missed-reviewer check:** territory scores are often one rep, which can mean "individual scores shared above her without her team knowing"; also a panel user |
| Dr Priya Nair | Rheumatologist, US | **Added by missed-reviewer check:** her CRM account ID is joined to prescribing data and shown in the CRM, which could trigger "her comments were used to target her with marketing" |

**Left out:** Dr Tomasz Kowalski (tags match, but medical is out of scope); Kevin Brennan (US studies out of scope, and the feature answers rather than triggers his "data that can't be compared with his sales results"); Sophie Laurent (no story shares HCP-level data with brand or marketing); Daniel Osei (no change to training insight); Dr Sarah Chen (medical out of scope).

**Consistency fixes before review:** Story 5 now names Veeva CRM alongside Vault CRM and Salesforce Life Sciences Cloud, because Halcyon (Jordan, Rachel) is still on Veeva CRM. Open: Priya is in the US, where the stories' GDPR and AI Act protections don't apply. She was asked to react under US rules.

## Verdict matrix

S = support, C = concerns, **B** = blocker

| Story | Elena | Helen | Marcus | Anja | Jordan | Rachel | Priya |
|---|---|---|---|---|---|---|---|
| 1. Explainable, decomposable score | S | S | S¹ | C | C | S | C |
| 2. Model versions | S | C | S | C | C | C | C |
| 3. Call-level feed to data lake | S | S | C | **B** | **B** | **B** | **B** |
| 4. Pre-registered outcome study | C | C | C | C | S | S | C |
| 5. Same benchmark in the customer's CRM | C¹ | S | C | C | C | C | C |

¹ "No direct stake" stated by the persona (see evidence check).

## Evidence check

All 36 evidence quotes were checked against the persona files by exact text match, and all were found. No quotes were invented.

- **"No direct stake" answers: 2.** Marcus on Story 1 (support, citing a nearby frustration about vague security answers) and Elena on Story 5.
- **Weak verdict:** Elena's **concerns** on Story 5 rests on "no direct stake". Her concern (sequencing the panel after the feed and the study) is a reasonable view, but nothing in her file drives it. Treat it as weak.

## Themes

1. **Story 3 is where the package lives or dies.** Four of seven personas block it, for different reasons: territory identifiers that are effectively individual (Jordan, Rachel, Anja), only a policy setting preventing joins to bonus or performance data (Jordan, Rachel), missing data protection foundations (Anja), and HCP data joined to prescribing with no protection that reaches the US (Priya). The three Corvane personas, who would use it, support it or have only operational concerns.
2. **A territory score is an individual score.** Anja, Jordan and Rachel all say a minimum group size must apply to the feed and the panel, not only to rep-first markets.
3. **Flags and defaults aren't enforcement.** Jordan ("A policy line isn't enforcement"), Rachel and Anja want contractual purpose limits, audit logs that a DPO or works council can read, and approvals beyond a single DPO setting.
4. **Rescoring must not extend retention.** Anja, Jordan and Priya each raise it independently on Story 2.
5. **Who can see call-level components and excerpts.** "Authorised analyst" is undefined (Anja, Jordan, Priya, Marcus). Priya adds patient details in excerpts.
6. **The remote-only sample.** Elena, Helen, Jordan and Rachel all note that remote calls are a minority of interactions. Elena wants selection bias analysed, not just stated.
7. **Who does the work.** Marcus wants ADVANCE AI to host, monitor and own the feed and panel. Helen and Elena want Vault CRM first and Salesforce later.
8. **Timing against the renewal.** Helen needs evidence before her renewal decision. Elena warns that the minimum data window may not allow it.

## Conflicts and how to handle them

| Conflict | Recommended handling |
|---|---|
| **Elena needs HCP account IDs to join to prescriptions; Anja wants HCP IDs pseudonymised by default; Priya wants no HCP-identifying fields (US).** | Deliver a customer-keyed token, not the raw CRM account ID. The customer maps it to the account inside its own environment, so Elena can still join, ADVANCE AI never handles the join, and access to the mapping is logged. Bar targeting use contractually. US gated (change 6). |
| **Rachel wants a manager view of each rep's weakest component this week; Jordan wants the rep to see first and no individual scores in the panel.** | Keep this package at team, territory and account level above the minimum group size. Per-rep coaching belongs in the rep-first coaching package, where the rep chooses what to share. Cross-reference it (change 24). |
| **Helen's VP wants one number per market; Elena wants lower-confidence markets excluded from comparisons.** | Show the flagged market's number with a visible caveat, and exclude it from cross-market ranking and comparisons by default (change 15). |
| **Helen needs evidence before renewal; Elena insists on a pre-registered plan with a real data window.** | Pre-register two outcomes: a fast one (HCP follow-up rate) reported before the renewal date, and prescribing later. State the minimum data window up front, so nobody pretends the slow one is ready early (change 10). |
| **Elena wants to re-score a held-out validation sample; Anja and Priya want transcripts minimised and not used for training.** | Let the customer re-score using its own retained calls, inside its environment and within retention. No use of customer data for model training without a contractual opt-in (changes 7 and 19). |

## Blockers

| Story | Persona | Quote (in voice) | Evidence from file |
|---|---|---|---|
| 3 | Dr Anja Becker | "That is a new purpose, and I need a lawful basis for it, documented per market. Also, 'deletion instructions' in the next feed run is not a deletion mechanism." | "A clear lawful basis for processing rep and HCP data, documented per market"; "No ability to delete one person's data on request" |
| 3 | Jordan Clarke | "'Territory' identifiers in a market with a handful of reps per territory are basically me… who stops someone joining it to bonus data? A policy line isn't enforcement." | "A written, enforceable limit on how APEX data can be used about individuals" |
| 3 | Rachel Okafor | "Call-level data in a lake with a pseudonymised rep ID is one join away from a league table, and head office has already done that to me once." | "Individual scores shared above her without her team knowing" |
| 3 | Dr Priya Nair | "My comments from a call end up next to my prescribing history. That is exactly 'used to target me.'… The privacy controls here are written for Europe." | "Finding out her comments were used to target her with marketing" |

**Condition that would become a blocker:** Anja says the lack of a stated position on training is "a 'no' for me" ("Recordings or transcripts used to train models without a contractual opt-out").

## Proposed changes

### Must
1. **Minimum group size on the feed and the panel (Story 3, Story 5).** No territory, team or region identifier below the minimum group size (default 5, configurable upwards only). Enforced server-side. Smaller groups are rolled up or suppressed. *Helps Anja, Jordan, Rachel (blockers on Story 3) and Anja (Story 5). Theme 2.*
2. **Binding purpose limitation with audit (Story 3).** The contract bars use of APEX data in pay, bonus, performance evaluation or HCP targeting and marketing. Feed tables carry a purpose tag. ADVANCE AI provides an access-logging pattern for the lake tables, plus an audit report that the DPO and, where one exists, the works council can review. *Helps Jordan, Rachel, Priya, Anja (blockers). Theme 3.*
3. **Rep identifiers need more than a setting (Story 3).** The pseudonymised rep identifier option requires DPO approval and, where a works council exists, a signed works agreement. First-line managers and affected reps are told what the feed contains before it is turned on. *Helps Jordan, Rachel, Anja (blockers). Theme 3.*
4. **Data protection preconditions before the feed can be enabled (Story 3).** A documented lawful basis per market, EU residency for the delivery path, a subprocessor list, and a deletion SLA (for example 30 days) with confirmation that the customer's lake has purged the records. *Helps Anja (blocker).*
5. **HCP identifiers tokenised by default (Story 3).** The feed carries a customer-keyed token that maps to the CRM account only inside the customer's environment. The feed contains no transcript text. *Helps Anja and Priya (blockers), and keeps Elena's join. Resolves conflict 1.*
6. **US gate (Story 3, Story 4, scope).** The feed and outcome studies aren't enabled for US HCPs until a US consent design exists that discloses analysis, outcome-study use and retention, and that guarantees an HCP's refusal never counts against the rep. *Helps Priya (blocker).*
7. **No training on customer data without opt-in; per-market kill switch (all stories).** A contractual statement that recordings and transcripts are not used to train or tune models without a contractual opt-in, and a per-market switch that turns off the feed and any individual-level data. *Helps Anja (stated "no" condition).*

### Should
8. **Access-controlled, logged component views (Story 1).** Call-level components and excerpts are restricted by role according to the market policy, every view is logged and exportable for the DPIA, the rep sees their own call first, and patient-related content is redacted. *Helps Anja, Jordan, Priya, Marcus. Theme 5.*
9. **Study design honest about the sample (Story 4).** Selection bias is a named item in the plan, with a sensitivity analysis. The remote share is a headline result. Each market, including DACH, is reported separately. The customer's analysts have the final say on controls and the minimum effect size. *Helps Elena, Helen, Jordan, Rachel. Theme 6.*
10. **Plan timed to the renewal (Story 4).** Pre-register a fast outcome reported before the renewal date and prescribing later. State the minimum data window. *Helps Helen, Elena. Conflict 4, theme 8.*
11. **Rescoring never extends retention (Story 2).** Parallel-run scores are deleted on the same schedule. "Cannot be rescored" is the default once retention ends. *Helps Anja, Jordan, Priya. Theme 4.*
12. **Model change discipline (Story 2).** Define what counts as a model change. Minimum parallel run of 8 weeks. Retired versions stay queryable for 12 months. Version the feed schema separately, with a deprecation window. Add a plain-language summary for leaders and a briefing for managers before reps see a shift. *Helps Elena, Marcus, Helen, Rachel.*
13. **ADVANCE AI owns the feed (Story 3).** ADVANCE AI hosts and monitors the feed and alerts first. Provide a published API spec, a sandbox, an SLA and an estimate of the customer's effort. Match-rate reporting by market, language and specialty. Document identifier behaviour on account merges and CRM migration. *Helps Marcus, Elena, Helen. Theme 7.*
14. **Vault CRM first; Salesforce on commitment (Story 5).** Document the mechanism, the objects read, API call volumes and a release-compatibility SLA. Make SSO and automated provisioning (SCIM) acceptance criteria. *Helps Marcus, Helen, Elena. Theme 7.*
15. **Confidence and version in the panel (Story 5).** Show the lower-confidence flag and model version. A flagged market still shows its number with a caveat, but is excluded from comparisons. *Helps Elena, Helen. Conflict 3.*
16. **DPO review of the analysis plan (Story 4).** A precondition for sign-off. The plan states the controller, lawful basis, minimisation and retention of the derived dataset. *Helps Anja, Priya.*

### Could
17. Delivery to any customer lake, not only Databricks, plus a ready-made Power BI dataset. *Helen.*
18. Country managers review component definitions and thresholds before go-live, with their input recorded. *Helen.*
19. Publish the lower-confidence threshold and per-language validation sample sizes in advance, and let the customer re-score a held-out sample of its own calls. *Elena.*
20. Commercial terms: parallel runs and rescoring are not billed as extra usage, and a scope or price adjustment applies if the study finds no link. *Helen.*
21. A plain-English study summary for first-line managers, shared at the same time as it goes up the line. *Rachel.*
22. Publish security documentation (SOC 2 or ISO 27001) and state the customer's technical effort in hours. *Marcus.*
23. Add a success metric for panel and feed adoption by managers. *Helen.*
24. Cross-reference the rep-first coaching package for per-rep coaching views. *Rachel (resolves conflict 2).*

## Outcome

Must and Should changes (1–16) accepted on 2026-12-17 and applied to the requirements. Could changes (17–24) not accepted.

## Confirmation round

All seven reviewers had concerns or blockers on stories that changed, so all seven were asked whether the revision resolved them (persona model: sonnet).

### Blockers

| Story | Persona | Earlier blocker | New status | What's left |
|---|---|---|---|---|
| 3 | Dr Anja Becker | Lawful basis, deletion, residency, subprocessors, HCP IDs | **partly resolved** | Lawful basis and HCP tokens are resolved. Residency covers only the delivery path (she wants storage, transcription and support access covered). Deletion doesn't cover ADVANCE AI backups or verification of the customer's purge. No notice of subprocessor changes. |
| 3 | Jordan Clarke | Territory = individual; policy isn't enforcement | **partly resolved** | Minimum group size and the works agreement for rep IDs are resolved. Purpose limitation is still contract-only; the works council has no defined right to receive the access report. |
| 3 | Rachel Okafor | One join from a league table; managers not involved | **partly resolved** | In markets without a works council (UK), managers are told but not consulted. Logging of who queries rep-level tables isn't explicit. |
| 3 | Dr Priya Nair | US HCP data joined to prescribing, protections written for Europe | **partly resolved** | Tokens, no transcript text and a US gate are in place. The prescribing join isn't tied to her opt-in, the purpose limit isn't grounded in US law, and the US consent design has no owner. |

### Concerns

| Persona | Earlier concern | New status |
|---|---|---|
| Dr Anja Becker | S1 role restriction, logging, export | resolved |
| Dr Anja Becker | S2 retention, parallel-run deletion | resolved |
| Dr Anja Becker | S4 DPO review of plan | resolved |
| Dr Anja Becker | S5 group size and panel logging | resolved |
| Dr Anja Becker | No training without opt-out | partly resolved (doesn't cover subprocessors) |
| Dr Anja Becker | Per-market kill switch | resolved |
| Dr Anja Becker | AI Act high-risk documentation | partly resolved (she warns it would become a blocker for Germany) |
| Jordan Clarke | S1 rep sees first; access by policy | resolved |
| Jordan Clarke | S1 German confidence flag | partly resolved |
| Jordan Clarke | S2 retention | resolved |
| Jordan Clarke | S5 no ranking or individual score | resolved |
| Jordan Clarke | S5 manager sees before rep | partly resolved |
| Rachel Okafor | S2 manager briefing | resolved |
| Rachel Okafor | S5 no ranking | resolved |
| Rachel Okafor | S5 per-rep coaching focus | not resolved (out of scope; Could 24 declined) |
| Rachel Okafor | S5 manager controls what reps see | not resolved |
| Rachel Okafor | S5 no added admin | partly resolved |
| Dr Priya Nair | S1 patient redaction, limited role | resolved |
| Dr Priya Nair | S2 fixed retention disclosed | partly resolved |
| Dr Priya Nair | S4 told before a US study, way to say no | partly resolved |
| Dr Priya Nair | S5 no HCP-level content or targeting | resolved |
| Dr Priya Nair | Refusal never counts against the rep | resolved |
| Dr Elena Rossi | S4 selection bias; customer final say | resolved |
| Dr Elena Rossi | S4 data window and timing | partly resolved |
| Dr Elena Rossi | S5 panel after feed and study | partly resolved |
| Dr Elena Rossi | S5 confidence flag and version | resolved |
| Dr Elena Rossi | Versions kept, parallel run, model change definition, match rate, schema | resolved |
| Dr Elena Rossi | Identifier rules on merges and migration | partly resolved |
| Helen Marsh | S2 plain summary for leaders | resolved |
| Helen Marsh | S2 parallel runs not billed | not resolved (Could 20 declined) |
| Helen Marsh | S4 interim result before renewal | partly resolved (no committed date) |
| Helen Marsh | S4 contractual terms if null | not resolved (Could 20 declined) |
| Helen Marsh | Flagged market keeps its number; Vault first | resolved |
| Helen Marsh | Power BI as a destination | not resolved (Could 17 declined) |
| Marcus Webb | S3 ADVANCE AI hosts, monitors, SLA | resolved |
| Marcus Webb | S3 named delivery pattern; effort estimate | partly resolved |
| Marcus Webb | S3 deletion work on his team | not resolved (worse) |
| Marcus Webb | S4 study environment and hours | not resolved |
| Marcus Webb | S5 mechanism, objects, API volumes | partly resolved |
| Marcus Webb | S5 SSO, SCIM, release SLA | resolved |
| Marcus Webb | Schema versioning | resolved |
| Marcus Webb | SOC 2 / ISO 27001 | not resolved (Could 22 declined; on his "say no" list) |

### New problems raised by the revision

- **Marcus Webb:** the revision moves a lot of new work into the customer's environment (holding the token key, logging access, purpose tags, monthly access reports, purge confirmations, acting on the kill switch), none of it estimated. He "can't approve yet" without a named delivery pattern, an hours estimate and SOC 2 or ISO 27001 reports. **Not a recorded blocker, but close to one.**
- **Elena Rossi and Helen Marsh:** no rule for a market withdrawn by the kill switch partway through a study. Elena: say the minimum group size doesn't suppress HCP tokens; publish the version-mapping method (she now thinks Could 19 should be Should); report flagged markets separately in the study so it isn't English-only by construction.
- **Jordan Clarke:** a group of 5 can still be traced back to one rep when someone joins or leaves (a difference attack). Germany should start rep-first by default. The works council should be told about kill-switch and enablement changes.
- **Dr Anja Becker:** no withdrawal terms for training opt-in; the kill switch doesn't say what happens to data already delivered; retention has no defaults by data type; no accuracy threshold for redaction.
- **Dr Priya Nair:** what happens to a call when an HCP refuses (it should not be recorded at all), and a combination of rep token, HCP token and prescribing in the US.
- **Rachel Okafor:** a minimum of 5 can blank the panel for sub-teams. Head office can set a market policy allowing identifiable call-level views without consulting managers.

**Result:** no blocker remains unresolved. All four Story 3 blockers are partly resolved. One more revision is optional, not required by the process.
