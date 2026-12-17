# Requirements: CRM-neutral APEX benchmark

**Source:** market gap (Gap B: "An explainable, CRM-neutral engagement benchmark validated against outcomes")
**Based on:** [market-analysis-2026-12-17.md](market-analysis-2026-12-17.md)
**Date:** 2026-12-17 (revised the same day after persona review; see Revision history)

---

## The feature in one sentence

The APEX score becomes a benchmark that customers can open up and test. Each score is broken into documented components that link back to the transcript, with access controlled and logged. Every score carries a model version, and changes are announced and run side by side before they take effect. Call-level data flows into the customer's data lake with tokenised identifiers, binding limits on purpose and minimum group sizes, so analysts can join it to outcomes without it becoming a rep league table or a targeting list. ADVANCE AI runs a pre-registered outcome study with the customer's insights team. The same score definition is shown inside the customer's CRM, starting with Vault CRM.

## Why this opportunity

### Why Gap B over A and C

- **It is the strongest defence against CRM-native AI.** Both CRM platforms now offer AI capture inside the system of record: Veeva AI Agents (Voice Agent, Free Text Agent, Pre-call Agent) have been available in Vault CRM since 3 Dec 2025, and Salesforce lists Agentforce Voice Based Visit Reporting. The market analysis concludes "do not compete on capture" and calls Gap B "the strongest defence against CRM-native AI" (market analysis, trend 1 and Gap B).
- **Evidence is thin across the market.** "Every vendor reports time saved or skill gains, and almost none is independently verified… Insights and analytics leads will ask for outcome evidence, which favours whoever can show it" (market analysis, trend 2). STEM AI claims 18 years of benchmarking data, but publishes no methodology (market analysis, section 2).
- **It matches a stated goal of this cycle:** "Find a position ADVANCE AI can defend as CRM platforms add their own AI call summaries" (`context/product.md`). The product context also notes that "How the score is calculated is not public", which is the gap this feature closes.
- **Gap A is already in discovery.** Rep-first coaching went through a full loop today ([requirements-2026-12-17-rep-first-coaching.md](requirements-2026-12-17-rep-first-coaching.md)), and its success metric 4 depends on the outcome evidence this feature provides. Gap C (medical) is out of scope.
- **It leads to a measurable outcome:** an outcome study that either supports APEX or doesn't, a renewal decision, and data feeds that are actually used.

### Who has the problem

- **Dr Elena Rossi (insights and analytics lead):** "Give me call-level data I can join to prescriptions, and I'll tell you if APEX matters." She has only a regional monthly export, so she "can't join it to account-level sales or prescription data". She would say no to "A score that can't be explained or reproduced", "Model changes that break comparisons over time" and "Results that only hold in English-language markets".
- **Helen Marsh (economic buyer):** "Veeva summarises the call. I need to know whether the call was any good, and whether that matters." She would say no to "No credible link between APEX and business outcomes by renewal". Her French country managers "question whether the benchmark reflects French prescribing culture".
- **Marcus Webb (commercial technology):** wants "An API or scheduled feed into the data lake, not a file someone emails" and would say no to "Anything that writes to core CRM objects without his approval".

### Why "CRM-neutral"

The market analysis says "customers increasingly run both Veeva and Salesforce". That claim could not be verified (see Claims checked). What can be supported is narrower: the top pharma CRM market is split between Veeva and Salesforce, and Veeva CRM customers are moving to Vault CRM. So the case for neutrality here is that **ADVANCE AI's clients sit on different CRMs and some are mid-migration**, and a benchmark tied to one CRM's data model can't be compared across clients or across a migration. It does not rely on individual customers running both.

## Claims checked

| # | Claim | Verdict | Corrected wording | Source |
|---|---|---|---|---|
| 1 | Veeva's Agentic Call Report and Voice Agent turn dictated notes into compliant call reports, available in Vault CRM since Dec 2025 | **corrected** | Veeva AI Agents (Pre-call, Voice and Free Text Agents) became available in Vault CRM on 3 Dec 2025. Agentic Call Report is a separate capability that Veeva lists as "Early" (1–10 customers), not part of that launch. | https://www.veeva.com/eu/resources/veeva-ai-agents-now-available-to-increase-productivity-and-customer-centricity/ ; https://www.veeva.com/medtech/products/commercial/ai-in-vault-crm/ |
| 2 | Salesforce Agentforce Life Sciences is used by 140+ organisations and offers voice-based visit reporting | **verified** (company-reported) | — Voice Based Visit Reporting is listed as a feature on the product page; its maturity is not stated. | https://www.salesforce.com/news/press-releases/2026/05/19/agentforce-life-sciences-140-organizations/ ; https://www.salesforce.com/life-sciences/cloud/customer-engagement/ |
| 3 | Customers increasingly run both Veeva and Salesforce | **unverified** | Not used. The requirements rely only on the split of the market between the two platforms and the Veeva CRM to Vault CRM migration. Secondary sources only (an analyst figure relayed on LinkedIn, a Nasdaq/Zacks article). | https://www.nasdaq.com/articles/veevas-vault-crm-emerging-standard-top-biopharma |
| 4 | Under the EU AI Act, AI used to monitor and evaluate the performance and behaviour of workers is high-risk | **verified** | — Annex III point 4(b). | https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3 |
| 5 | Pseudonymised data is still personal data under GDPR if it can be linked back to a person with additional information | **verified** | — GDPR Recital 26. | https://gdpr-info.eu/recitals/no-26/ |

## Cross-cutting requirements

These apply to every story. They were added after the persona review (changes 2, 7).

- **Binding purpose limitation.** The customer contract states that APEX data (scores, components, excerpts, the feed and study outputs) may not be used for pay, bonus or performance evaluation of individual employees, or for targeting or marketing to individual HCPs. The DPIA documentation pack restates this, together with a template clause for a works agreement.
- **No training on customer data without opt-in.** Recordings, transcripts and derived data are not used to train or tune ADVANCE AI's models unless the customer has opted in by contract. Validation in this package uses ADVANCE AI's own validation sets and, where the customer asks, the customer's own retained calls inside the customer's environment (Story 1).
- **Per-market kill switch.** For each market, the customer's DPO can turn off the call-level feed and any individual-level data. This takes effect within 24 hours and is logged.
- **Minimum group size.** No territory, team or region identifier, score or view is produced for a group below the minimum group size (default 5 reps, configurable upwards only). This is enforced server-side. Smaller groups are rolled up to the next level or suppressed with "Group too small to show".
- **Personal data in excerpts.** Before any transcript excerpt is shown, it is checked for patient-related details and HCP or rep names, which are redacted. An excerpt that can't be reliably redacted is not shown.

## User stories

### Story 1: An APEX score that can be decomposed and explained
**Persona:** `personas/elena-rossi.md`
**As** the head of commercial insights and analytics, **I want** every APEX score broken into documented components, each linked to the transcript evidence behind it, and a methodology pack covering inputs, validation and known limitations by language, **so that** I can explain and reproduce the score before I put my name to it.

**Acceptance criteria**
- **Given** a call has been scored, **when** a user whose role the market policy allows opens its score, **then** they see the component scores (for example question balance, HCP talk share, discussion of the HCP's stated needs), the weight of each, and for each component the redacted transcript excerpts that drove it.
- **Given** a call has been scored, **when** components are generated, **then** the rep who held the call can see them for their own call before anyone else. In markets with a rep-first or aggregate-only policy, no other role can see call-level components for an identifiable rep.
- **Given** anyone opens call-level components or excerpts, **when** the view loads, **then** the access is logged (who, which call, when, under which role), and the DPO can export the log for the DPIA.
- **Given** an analyst requests it, **when** they download the methodology pack, **then** it includes the input features, how components are combined, the validation dataset and results, and accuracy by language and market, including where it is weaker.
- **Given** a language or market where validation shows performance below the documented threshold, **when** scores from it are displayed or exported, **then** they carry a "lower confidence" flag and are excluded from cross-market benchmark comparisons by default.
- **Edge case:** **Given** a call where a component cannot be calculated (for example the HCP barely speaks), **when** the call is scored, **then** the component is shown as "not calculable" with the reason, and the overall score is either recalculated on the remaining components with that noted, or withheld. It is never filled with an average.
- **Edge case:** **Given** a component would rely on inferring emotion from the voice of the rep, **when** the model is designed, **then** that component is not used. Components describe observable conversational behaviour or the content of what was said.
- **Edge case:** **Given** an excerpt contains a patient detail mentioned by the HCP, **when** it is prepared for display, **then** the detail is redacted, or the excerpt is withheld if redaction is not reliable.

**Constraints:** explainability for compliance teams and country managers; no emotion inference from voice about employees; role-based, logged access by market policy; excerpt redaction (cross-cutting).

### Story 2: Model versions that don't break trend lines
**Persona:** `personas/elena-rossi.md` (also serves `personas/helen-marsh.md`)
**As** the head of commercial insights and analytics, **I want** every score stamped with a model version, advance notice of changes, a parallel run and history rescored under the new version, **so that** my trend lines still mean something after a model update.

**Acceptance criteria**
- **Given** any score is displayed or exported, **when** it is read, **then** it carries the model version that produced it.
- **Given** any change to retraining, input features, component weights, thresholds or the underlying language or speech model, **when** it is planned, **then** it counts as a model change and follows this story. Nothing ships as an unannounced "minor update".
- **Given** a new model version is planned, **when** it is announced, **then** customers get at least 60 days' notice, a changelog of what changed and why, the expected effect on scores by market and language, a one-page plain-language summary for leaders, and a briefing note for first-line managers before any shift is visible to reps.
- **Given** the parallel-run period, **when** calls are scored, **then** both the old and new versions are produced for at least 8 weeks, and both are available in the export, so analysts can measure the shift.
- **Given** the new version goes live, **when** the customer requests it, **then** historical calls still within the retention period are rescored under the new version and labelled as rescored. The retired version stays queryable for 12 months after retirement.
- **Given** the feed schema changes, **when** the change is planned, **then** it is versioned separately from the model, announced in the same changelog, and the old schema is supported for at least 90 days.
- **Edge case:** **Given** the source transcripts for older calls have been deleted under the retention policy, **when** rescoring is requested, **then** those periods are marked "cannot be rescored", and the documented mapping between versions is supplied instead, with its error. This is the expected outcome. Rescoring never extends retention.
- **Edge case:** **Given** the parallel run has ended, **when** retention periods expire, **then** parallel-run scores are deleted on the same schedule as the originals.

**Constraints:** rescoring may only use data still held within the retention period, and no data is kept longer for the purpose of rescoring; the changelog is part of the documentation pack used for DPIAs.

### Story 3: Call-level data in the customer's data lake, joinable to outcomes
**Persona:** `personas/elena-rossi.md` (with `personas/marcus-webb.md`)
**As** the head of commercial insights and analytics, **I want** call-level APEX scores and components delivered to our data lake by a supported feed, with identifiers that I can map to the HCP account in our CRM inside our own environment, **so that** I can join them to account-level sales and prescription data.

**Acceptance criteria**

*Before the feed can be enabled in a market*
- **Given** a market, **when** the customer asks to enable the feed, **then** it can't be enabled until the following are recorded: a documented lawful basis for the market; confirmation that the delivery path stays in the EU (for EU markets); the subprocessor list; the agreed deletion SLA; and DPO approval.
- **Given** a US market, **when** the customer asks to enable the feed for US HCPs, **then** it stays disabled until a US consent design exists. That design must tell the HCP what is analysed, that data may be used in outcome analysis, and how long it is kept, and must guarantee that an HCP's refusal never counts against the rep.

*What the feed contains*
- **Given** the feed is configured, **when** it runs, **then** it delivers each call's ID, date, market, language, channel, model version, overall score, component scores, confidence flag and an **HCP token**, in a documented, versioned schema. The feed contains no transcript text.
- **Given** an HCP token, **when** the customer wants to join to account data, **then** it maps the token to its CRM account ID using a key that only the customer holds, inside its own environment. ADVANCE AI never performs the join and never receives prescription data. Access to the mapping is logged in the customer's environment, using the logging pattern ADVANCE AI documents.
- **Given** the market's policy does not allow individual-level rep data, **when** the feed runs, **then** it contains no rep identifier. Territory, team or region identifiers are included only above the minimum group size.
- **Given** the customer wants a pseudonymised rep identifier for analysis, **when** it is requested, **then** it requires DPO approval and, in any market with a works council, a signed works agreement covering that use. First-line managers and affected reps are told what the feed contains before it is turned on. The identifier is treated as personal data, and the re-identification key is held only by the customer.
- **Given** feed tables are delivered, **when** they land in the lake, **then** each carries a purpose tag that matches the contract's purpose limitation, and ADVANCE AI supplies a monthly access report template that the DPO and, where one exists, the works council can review.

*Operation*
- **Given** the feed is running, **when** it runs, **then** ADVANCE AI hosts and monitors it, publishes the API spec, provides a sandbox, and meets a documented SLA. ADVANCE AI is the first to detect and alert on failures. The customer's technical effort to set it up is estimated in hours before contract.
- **Given** a feed run fails or is incomplete, **when** the next run starts, **then** missing data is backfilled, and the customer's named technical contact is alerted with the cause.
- **Given** a feed run completes, **when** the match-rate report is produced, **then** it is broken down by market, language and HCP specialty, so unmatched records can be checked for bias.
- **Given** an HCP account is merged or deactivated in the CRM, or the customer migrates between CRMs, **when** the feed runs, **then** the documented identifier rules say how tokens are carried over, so the series stays joinable.
- **Edge case:** **Given** an HCP has withdrawn consent or asked for deletion, **when** the request is processed, **then** ADVANCE AI deletes its copy, sends a deletion instruction through the feed, and the customer confirms the purge from its lake within the deletion SLA (default 30 days). Unconfirmed deletions are escalated to the DPO.

**Constraints:** GDPR (pseudonymised and tokenised data remain personal data; purpose limitation); EU AI Act (a feed that lets the customer evaluate individual reps' performance would be high-risk under Annex III 4(b), so rep identifiers need DPO approval and, where relevant, a works agreement); EU data residency; delivery to the customer's data platform (for example Databricks), not emailed files; cross-cutting purpose limitation, kill switch and minimum group size.

### Story 4: A pre-registered outcome study with the customer's insights team
**Persona:** `personas/helen-marsh.md` (with `personas/elena-rossi.md`)
**As** the Head of Customer Engagement Excellence, **I want** a joint study, agreed in advance with my analytics team, that tests whether APEX relates to an outcome my VP cares about, **so that** I can make the renewal decision on evidence, whatever the answer is.

**Acceptance criteria**
- **Given** the customer agrees to a study, **when** the analysis plan is drafted, **then** the customer's DPO reviews it before sign-off, and the plan states the controller for each dataset, the lawful basis, the data minimisation applied and the retention of the derived dataset.
- **Given** the plan is agreed, **when** it is signed, **then** ADVANCE AI and the customer's insights team have signed it before any outcome data is examined. It sets out the outcomes, time lags, controls, markets and the minimum effect worth acting on. The customer's analysts have the final say on the controls and the minimum effect.
- **Given** a renewal or decision date, **when** the plan is drafted, **then** it pre-registers two outcomes: a fast one (for example HCP follow-up meeting rate) that will be reported before the decision date, and a slower one (for example account-level new prescriptions) reported later. It states the minimum data window each needs, and whether the fast one can be ready in time.
- **Given** only some interactions are analysed (for example remote calls), **when** the plan is drafted, **then** selection bias is a named item. Accounts with analysed calls are compared with accounts without on potential and prior prescribing, and a sensitivity analysis is pre-specified.
- **Given** the study completes, **when** results are reported, **then** the first page states what share of field interactions the analysed calls represent. The report includes effect sizes with confidence intervals and results for each market separately (including DACH where included). A null or negative result is reported if that is what was found.
- **Given** the customer's analysts want to check the work, **when** they request it, **then** they get the code and the derived dataset within their own environment, so they can reproduce the result.
- **Given** a US market, **when** a study is proposed, **then** it doesn't start until the US consent design (Story 3) is in place and HCPs have been told their call data may be used in outcome analysis.
- **Edge case:** **Given** a market has too few calls for the planned analysis, **when** the study is run, **then** that market is reported as "insufficient data" rather than pooled silently.

**Constraints:** outcome analysis at account, territory or market level, never used to evaluate individual reps; the customer's prescription data stays in the customer's environment; cross-cutting purpose limitation.

### Story 5: The same benchmark inside the customer's CRM
**Persona:** `personas/helen-marsh.md` (with `personas/marcus-webb.md`)
**As** the Head of Customer Engagement Excellence, **I want** APEX shown inside the customer's CRM (Veeva CRM, Vault CRM or Salesforce Life Sciences Cloud) using the same score definition and model version as the data lake feed, **so that** managers see it where they work and the benchmark means the same thing across markets, clients and a CRM migration.

**Acceptance criteria**
- **Given** a manager opens a territory or team in the customer's CRM, **when** APEX data exists above the minimum group size, **then** an embedded, read-only panel shows the score, its components and the trend, with the model version and any lower-confidence flag.
- **Given** a market's score is flagged as lower confidence, **when** it is shown, **then** its number is still displayed, with a visible caveat, and it is excluded from cross-market comparisons and rankings.
- **Given** a group below the minimum group size, **when** the panel is rendered, **then** it shows "Group too small to show". The panel never shows an individual rep's score or a ranking of reps, in any market.
- **Given** the customer runs different CRMs in different markets, or is migrating between them, **when** scores are compared, **then** they are calculated identically from the conversation, regardless of CRM, and the CRM is recorded only as a source attribute.
- **Given** the integration is installed, **when** it runs, **then** it writes to no core CRM object unless the customer's CRM owner has approved a named custom object or field. The documentation lists the mechanism used, every object and field read, and the expected API call volumes.
- **Given** a user opens the panel, **when** they sign in to the CRM, **then** single sign-on applies with no separate sign-in, and panel access is provisioned and removed automatically (SCIM or equivalent). Panel views are logged in the same audit trail as Story 1.
- **Given** the build order, **when** it is planned, **then** Vault CRM comes first. Panels for Salesforce Life Sciences Cloud and Veeva CRM are built when a client on that CRM commits.
- **Edge case:** **Given** a CRM release changes the API the panel depends on, **when** the release reaches the customer's sandbox, **then** ADVANCE AI has tested compatibility before the release reaches production, under a release-compatibility SLA with a named owner, and the customer's CRM owner is told of any issue.

**Constraints:** CRM owner approval for any write; single sign-on and automated provisioning; minimum group size; no individual scores or rankings; consistent with each market's visibility policy.

## One-page spec

**Problem.** Both CRM platforms now include AI call capture, so customers are asking why they should pay separately for call analysis. ADVANCE AI's answer is that APEX measures whether a call was any good, but the score is opaque ("how the score is calculated is not public"), changes without notice, and reaches analysts only as a regional monthly file that can't be joined to outcomes. The people who decide renewals can't test the claim, so they can't defend it.

**Proposed solution.** An open, testable benchmark: component-level scores linked to redacted transcript evidence, with role-based, logged access; a methodology pack with validation by language; versioned models with notice, a parallel run and rescoring that never extends retention; a supported call-level feed to the customer's data lake with HCP tokens that only the customer can map, minimum group sizes, binding limits on purpose and data protection checks before it can be turned on; a pre-registered outcome study with a fast outcome timed to the renewal; and an embedded, read-only panel in Vault CRM first, using the same definition across CRMs. No training on customer data without opt-in, and a per-market kill switch.

**Success metrics**

| # | Metric | Target (initial, to validate) | How measured |
|---|---|---|---|
| 1 | Analysis plans signed with a customer insights team | 2 customers within 2 quarters of release | Signed plans |
| 2 | Fast outcome reported before the customer's decision date, whatever the result | First study, before Corvane's renewal decision | Study report delivered |
| 3 | Call-level feed match rate to CRM accounts | ≥ 90% of calls matched, with no market or specialty below 80% | Match-rate report per run |
| 4 | Model changes shipped with full notice and a parallel run | 100% | Release records |
| 5 | Customers querying the feed in their own environment | 50% of customers with the feed enabled query it monthly | Feed access logs (customer-reported where needed) |
| 6 | Renewals where outcome evidence was cited in the decision | Tracked from first study onward | Account team record |
| 7 | Feed enablements blocked by DPO or works council after preconditions were met | 0 | Customer milestone record |

**Risks**
- **The study finds no link.** This is a real risk to the business, not just the feature. Pre-registration means it can't be hidden. Mitigation: agree the outcome and effect size with the customer up front, and position a null result as useful knowledge (for example, the score works in some markets and not others).
- **Explainability exposes weaknesses** (for example weaker performance in French or German), which may fuel country managers' distrust.
- **Call-level data creates a back door to rep evaluation**, which could make the system high-risk under the AI Act. Mitigated by the minimum group size, the purpose limitation, the works agreement requirement and the kill switch, but these depend partly on the customer honouring the contract.
- **Only remote calls are analysed** (about a quarter of interactions at Corvane), so outcome links may be weak or biased. Mitigated by the selection-bias analysis, not removed.
- **The fast outcome may not be ready before the renewal**, depending on the data window.
- **Publishing methodology helps competitors.** Mitigation: publish components and validation, not weights or training data.
- **Supporting several CRMs** increases maintenance. Mitigation: Vault CRM first, others on commitment.

**Open questions**
- Which outcomes should be pre-registered first: is HCP follow-up rate a credible fast outcome for a VP?
- Should methodology documentation be public, or available only to customers under NDA?
- Is there a minimum data volume per market below which APEX should not be shown as a benchmark at all?
- How can a purpose limitation on the customer's own data lake be verified beyond contract and access reports?
- What does the US consent design look like, and who in ADVANCE AI owns it?

**Out of scope**
- Individual rep scores or rankings for performance or pay processes.
- Per-rep coaching views for managers (see the rep-first coaching package).
- Medical (MSL) conversations (Gap C).
- Writing APEX into core CRM objects.
- Capturing face-to-face calls.
- Enabling the feed or outcome studies for US HCPs before a US consent design exists.

## Revision history

### 2026-12-17: Persona review, Must and Should changes accepted
- **Review:** [persona-review-2026-12-17-crm-neutral-apex-benchmark.md](persona-review-2026-12-17-crm-neutral-apex-benchmark.md) (Dr Elena Rossi, Helen Marsh, Marcus Webb, Dr Anja Becker, Jordan Clarke, Rachel Okafor, Dr Priya Nair)
- **Accepted (Must):**
  1. Minimum group size on the feed and the panel: cross-cutting, Story 3, Story 5 (blockers from Anja, Jordan, Rachel).
  2. Binding purpose limitation with purpose tags and an access report: cross-cutting, Story 3 (blockers from Jordan, Rachel, Priya, Anja).
  3. Pseudonymised rep identifier needs DPO approval and a works agreement, and managers and reps are told: Story 3 (Jordan, Rachel, Anja).
  4. Data protection preconditions before enabling the feed (lawful basis, EU residency, subprocessors, deletion SLA with purge confirmation): Story 3 (Anja).
  5. HCP tokens that only the customer can map, and no transcript text in the feed: Story 3 (Anja, Priya).
  6. US gate on the feed and outcome studies until a US consent design exists: Story 3, Story 4, scope (Priya).
  7. No training on customer data without opt-in, and a per-market kill switch: cross-cutting (Anja).
- **Accepted (Should):**
  8. Role-based, logged component views, the rep sees their own call first, patient details redacted: Story 1, cross-cutting (Anja, Jordan, Priya, Marcus).
  9. Study plan names selection bias, gives the remote share up front, reports by market, customer has the final say on method: Story 4 (Elena, Helen, Jordan, Rachel).
  10. Fast and slow outcomes pre-registered, timed to the decision date: Story 4 (Helen, Elena).
  11. Rescoring never extends retention: Story 2 (Anja, Jordan, Priya).
  12. Model change definition, 8-week parallel run, retired versions kept for 12 months, schema versioning, summaries for leaders and managers: Story 2 (Elena, Marcus, Helen, Rachel).
  13. ADVANCE AI hosts and monitors the feed, with API spec, sandbox, SLA, effort estimate, match rate by segment and identifier rules: Story 3 (Marcus, Elena, Helen).
  14. Vault CRM first, other CRMs on commitment; mechanism and API volumes documented; SSO and SCIM: Story 5 (Marcus, Helen, Elena).
  15. Confidence flag and model version in the panel; flagged markets keep their number but are excluded from comparisons: Story 5 (Elena, Helen).
  16. DPO review of the analysis plan before sign-off: Story 4 (Anja, Priya).
- **Not accepted (Could):** 17 delivery to any lake plus a Power BI dataset (Helen); 18 country managers review component definitions (Helen); 19 publish thresholds in advance and re-score a held-out sample (Elena); 20 commercial terms for parallel runs and a null result (Helen); 21 plain-English study summary for managers (Rachel); 22 security documentation and effort in hours (Marcus); 23 panel adoption metric (Helen); 24 cross-reference to rep-first coaching (Rachel; noted in Out of scope). No Must change was declined.
- **Confirmation round:** all four Story 3 blockers (Anja, Jordan, Rachel, Priya) are now **partly resolved**; none is unresolved. Marcus Webb can't approve yet without a named delivery pattern, an hours estimate for his team and SOC 2 or ISO 27001 reports (Could 22 was declined). See the persona review for details.
- **Next step:** [interview-guide-2026-12-17-crm-neutral-apex-benchmark.md](interview-guide-2026-12-17-crm-neutral-apex-benchmark.md)
