# Interview guide: CRM-neutral APEX benchmark

**Date:** 2026-12-17
**Requirements:** [requirements-2026-12-17-crm-neutral-apex-benchmark.md](requirements-2026-12-17-crm-neutral-apex-benchmark.md)
**Persona review:** [persona-review-2026-12-17-crm-neutral-apex-benchmark.md](persona-review-2026-12-17-crm-neutral-apex-benchmark.md)

> The persona review was simulated. Everything it found is a hypothesis to test with real people, not evidence.

## What to learn

1. **Is joinable, call-level data what actually unlocks a renewal decision?** Or do buyers decide on something else (price, CRM consolidation, a Veeva bundle)?
2. **Can an outcome study finish before a real renewal?** What is the shortest data window that an insights team would accept for a fast outcome, and is HCP follow-up rate credible to a VP?
3. **Will analysts accept customer-held HCP tokens and no rep identifier?** Can they still build a defensible outcome model, using territory as the control?
4. **Is a contract-based purpose limitation enough** for works councils and DPOs, or do they need technical enforcement, such as join restrictions or a council-owned access report? (Conflict: analysts' need to join vs reps' fear of bonus data.)
5. **Is a minimum group size of 5 safe and still useful?** Can a group of 5 be traced back to one rep, and does it blank the view for small sub-teams? (Conflict between Jordan and Rachel.)
6. **How much work does the feed put on the customer's commercial technology team** (token key, access logs, purge confirmations, kill switch)? Is that a deal-breaker compared with a "free" Vault CRM agent?
7. **What would US HCPs accept?** Would they agree to their call data being joined to their prescribing for outcome analysis, and what consent wording and refusal behaviour would they need? (Open blocker area: Priya, partly resolved.)
8. **Does showing per-language validation help or hurt trust** with country managers in France and Germany?

## Who to talk to

| Role | How many | Why |
|---|---|---|
| Head of commercial insights and analytics at a current client (EU) | 3 | The main user. Simulated Elena backed the feed and the study, but real analysts may need rep effects or different outcomes. |
| Head of customer engagement excellence, or equivalent renewal owner | 3 | Tests whether outcome evidence actually drives renewal, and the timing (simulated Helen). |
| Commercial technology director or CRM owner (Vault CRM; one on Salesforce if possible) | 3 | Simulated Marcus "can't approve yet" because of unestimated work and no SOC 2. The most likely real blocker. |
| Data protection officer at an EU client with German operations | 2 | Tests whether the preconditions and tokenisation are enough, and the AI Act documentation gap (simulated Anja). |
| Works council member or rep advising on AI tools (Germany or Austria) | 3 | Four simulated blockers turned on rep identifiability. Only real councils can say whether contract and logs are enough (simulated Jordan). |
| First-line sales manager (UK, no works council) | 3 | Tests the league-table fear and whether the panel is useful above the group-size minimum (simulated Rachel). |
| US specialist physician who meets reps (recruited through an agency, with fair-market-value honoraria and compliance approval) | 4 | Priya's blocker was only partly resolved, and there is no US consent design yet. |

**Total:** 21 interviews. Prioritise the commercial technology, insights and works council interviews, because those three groups decide whether the feed can exist.

## Questions for each role

Ask about past behaviour and current workarounds. Don't describe ADVANCE AI's feature until the last five minutes.

### Insights and analytics lead
1. Tell me about the last time you were asked whether a vendor's score was worth renewing. What did you do?
2. What data did you have, and what did you wish you had?
3. Walk me through how you joined a third-party dataset to prescription data the last time you did it. Where did the identifiers come from?
4. When a vendor changed its model, how did you find out, and what happened to your analysis?
5. How did you control for rep or territory effects in your last field-effectiveness model?
6. What would make you trust a vendor's validation results?
7. When your analysis disagreed with what the business wanted to hear, what happened next?

### Renewal owner
1. Tell me about the last renewal of a field analytics tool. Who was in the room, and what decided it?
2. What evidence did your VP ask for? What did you actually show?
3. How did the timing of that evidence line up with the renewal date?
4. How have you answered "the CRM already does this"?
5. What happened in the last market where a rollout stalled?

### Commercial technology or CRM owner
1. Tell me about the last integration you approved into the CRM or data lake. How long did it take, and what slowed it?
2. What ongoing work does that integration create for your team each month?
3. Walk me through the last vendor security review. What documents did you need first?
4. When a vendor's feed broke, who noticed first, and what happened?
5. How do you handle deletion requests that reach data already in your lake today?
6. What did you cut last time you had to reduce vendors?

### Data protection officer
1. Tell me about the last DPIA you did for a tool that analysed employee conversations. What took the longest?
2. When a team wanted to join two datasets for a new purpose, how did you handle it?
3. How do you check today that a purpose limitation in a contract is followed?
4. What did your last works council ask for that you hadn't expected?
5. How are you preparing for AI Act obligations on tools that touch worker evaluation?

### Works council member or rep advisor
1. Tell me about the last time the council was asked to approve a tool that analysed work. What did you ask for?
2. What happened in the end? What made the difference?
3. Have you ever found out data was used in a way that wasn't agreed? How did you find out?
4. In your team, how many people would have to be in a group before you'd feel a group figure isn't about you?
5. What would the council need to see, and how often, to trust an agreement is being kept?

### First-line sales manager
1. Tell me about the last time you saw a performance figure for your team that surprised you. Where did it come from?
2. What happened when your team saw it?
3. What did you open before your last one-to-ones, and what did you skip?
4. When head office changed what it could see about your team, how did you find out?
5. How small are the sub-teams or territories you manage? What do you see about them today?

### US physician
1. Tell me about the last time a rep asked to record a meeting with you. What did they say, and what did you decide?
2. What did you assume would happen to the recording?
3. Have you ever found out that something you said to a pharma company was used in a way you didn't expect? What happened?
4. What would you want to be told before agreeing?
5. If you said no, what would you expect to happen to that conversation?
6. How do you feel about information on your prescribing being used by pharma companies today?

**At the end only:** briefly describe the concept (an explainable score, a call-level feed with tokens only the customer can map, an outcome study, a panel in the CRM) and ask: "What worries you about this? What would have to be true for you to support it?"

## What would change our mind

| Assumption | Confirms it | Disproves it |
|---|---|---|
| Joinable call-level data drives the renewal decision | Renewal owners describe past renewals that turned on outcome evidence; analysts name joins they couldn't make | Renewals decided on price, vendor consolidation or a CRM bundle regardless of evidence |
| A fast outcome can be ready before renewal | Analysts accept a 3–6 month window and HCP follow-up as meaningful | Analysts insist on 12+ months of prescribing lag, or VPs dismiss follow-up rate |
| Customer-held tokens and no rep ID still support a defensible model | Analysts describe models that use territory controls today | Analysts say rep effects are essential and will push for rep IDs everywhere |
| Contract plus access reports satisfy works councils | Councils describe agreements based on contract and audit that they trust | Councils describe enforcement failures, or demand technical join restrictions |
| A group of 5 is safe and useful | Councils accept 5; managers' sub-teams are mostly above 5 | Councils want 8 or more, or managers' groups are mostly below 5 |
| The customer's technical workload is acceptable | CRM owners describe similar duties already done for other vendors | CRM owners say the duties alone would stall the project, or SOC 2 is a gate we can't meet yet |
| US HCPs would consent to outcome analysis | Physicians accept it with clear notice and a refusal that has no consequences | Physicians say a prescribing join would make them refuse recording altogether |
| Showing validation by language helps trust | Country managers describe trusting scores they can inspect | Documented weaker results become the reason to reject the score |

## Simulated signals to check

Listen for these. If real interviewees don't say something like them, the simulation was wrong.

1. **Elena Rossi (insights lead):** "Give me call-level data I can join to prescriptions, and I'll tell you if APEX matters." *Is joinable data really the unlock, or a nice-to-have?*
2. **Jordan Clarke (rep, works council advisor):** "'Territory' identifiers in a market with a handful of reps per territory are basically me… A policy line isn't enforcement." *Do real councils reject group-level data and contract-only enforcement?*
3. **Marcus Webb (CRM owner), confirmation round:** the revision adds work for his team (holding the token key, access logs, purge confirmations) with no hours attached, so "it goes in the queue behind twelve other things." *Does real customer effort, rather than privacy, become the blocker?*
