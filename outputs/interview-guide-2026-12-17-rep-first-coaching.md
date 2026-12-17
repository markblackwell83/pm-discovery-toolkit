# Interview Guide: Rep-first coaching

**Date:** 2026-12-17
**Requirements:** [requirements-2026-12-17-rep-first-coaching.md](requirements-2026-12-17-rep-first-coaching.md)
**Persona review:** [persona-review-2026-12-17-rep-first-coaching.md](persona-review-2026-12-17-rep-first-coaching.md)

> This guide turns simulated persona feedback into questions for real customers. Nothing in the persona review counts as evidence until it has been heard from real people. This guide was written by hand after the loop, following Step 8 of the current discovery loop.

---

## What to learn

| # | Research question | Comes from |
|---|---|---|
| R1 | Will reps open and act on private feedback when nobody else is watching? | Assumption 1 |
| R2 | Will managers and buyers accept losing default visibility of individual reps? | Assumption 2, conflict C2 |
| R3 | Is feedback based only on remote calls credible to reps whose calls are mostly face to face? | Assumption 3, theme 1 |
| R4 | What evidence does a buyer need at renewal, and how soon do they need it? | Helen's blocker on Story 5 |
| R5 | What would a works council need to see before approving: technical enforcement, contractual limits or both? | Assumption 4, Jordan's condition on Story 4 |
| R6 | Can behaviour change be measured and linked to outcomes without recreating individual scores? | Assumption 5, Elena's blocker, conflict C1 |
| R7 | What does putting coaching into the CRM actually involve for the customer's technology team? | Marcus's blocker on Story 2 |

## Who to talk to

Recruit from current clients through customer success, with a mix of markets and at least one German or Austrian client.

| Role | How many | Why |
|---|---|---|
| Field sales reps | 5, including 2 in Germany or Austria | The people the design depends on (R1, R3, R5) |
| First-line sales managers | 4 | They lose default visibility and gain shared moments (R2, R3) |
| Heads of customer engagement or commercial excellence | 2, ideally with a renewal in the next two quarters | They decide renewal and need evidence (R2, R4) |
| Commercial insights and analytics leads | 2 | They will judge whether the measures hold up (R4, R6) |
| Data protection officers or works council members | 2, from the German market | They can stop the rollout (R5) |
| CRM or commercial technology owners | 2 | They own the integration (R7) |
| Field training managers | 2 | Potential users of team skill themes (R1, R6) |

That is 19 conversations of 30 to 45 minutes each. If time is short, start with reps, first-line managers and one buyer, because R1 to R4 decide whether the feature is worth building at all.

## Questions by role

Ask about past behaviour and current workarounds. Don't describe the feature until the last five minutes, and only then ask for reactions.

### Field sales reps
1. Tell me about the last time you got feedback on a call. Who gave it, and what did you do with it?
2. When did you last look at any feedback or score about your calls on your own, without being asked to? What prompted it?
3. Roughly what share of your conversations with doctors last month were remote, and what share were face to face?
4. Tell me about a time feedback felt unfair or didn't match how you sell. What made it feel that way?
5. What do you share with your manager before a one-to-one today, and how do you decide?
6. Who do you think can currently see data about your calls? How do you know?
7. (Germany and Austria) What have you heard from the works council about tools that analyse calls? What worries people most?

### First-line sales managers
1. Walk me through how you prepared for your last one-to-one. What did you look at, and how long did it take?
2. When did you last use the call analysis report? What did you do with it?
3. Tell me about a time you coached on something specific from a call. Where did that moment come from?
4. How do your reps react when feedback comes from a system rather than from you?
5. What would you lose if you could no longer see individual call data unless a rep shared it?
6. How do you decide which rep needs your time most in a given week?

### Heads of customer engagement or commercial excellence
1. Tell me about your last renewal discussion for a field tool. What evidence did leadership ask for?
2. What would "this worked" mean to your VP, and how soon would they expect to see it?
3. How are individual call scores used today above first-line managers? Who asked for that?
4. Which markets are you unable to roll out to, and what is stopping you?
5. If individual data stayed with reps and their managers, what would you still need to see?

### Commercial insights and analytics leads
1. Tell me about the last time you tried to link a field metric to a business outcome. What data did you use, and what got in the way?
2. At what level can you join field activity to sales or prescription data today: rep, territory, account or region?
3. How do you handle a vendor score that changes when the vendor updates its model?
4. What would you need before trusting a "skills improved" measure?
5. What governance applies when you join people data to sales data?

### Data protection officers and works council members
1. Tell me about the last tool that analysed employee conversations that you reviewed. What decided the outcome?
2. Which questions took longest to resolve, and why?
3. When a vendor says a protection is "configurable", how do you treat that?
4. What would a works agreement for call coaching need to contain?
5. How would you check that what was agreed is actually enforced in the product?

### CRM or commercial technology owners
1. Tell me about the last third-party panel or extension you added to the CRM. How long did it take, and who maintains it?
2. What happened to it after the last CRM release?
3. Which integration methods do you allow, and which do you avoid?
4. What do you need from a vendor before something goes into your release queue?

### Field training managers
1. How did you decide what to cover in your last training programme?
2. How did you know whether it worked?
3. What size are your typical training cohorts?
4. Where do your roleplay scenarios come from today?

## What would change our mind

| Assumption | Evidence that would confirm it | Evidence that would disprove it |
|---|---|---|
| Reps will act on private feedback | Reps describe looking at feedback or recordings on their own and changing something as a result | Reps only look at feedback when a manager asks, or describe ignoring self-service tools |
| Managers will accept losing default visibility | Managers say they coach on a few specific moments and rarely use individual scores, or prefer reps to bring examples | Managers rely on individual scores to decide where to spend time and see rep-chosen sharing as cherry-picking |
| Remote-only feedback is credible | Reps see remote calls as representative, or the remote share is higher than the persona files suggest | Reps describe remote calls as unrepresentative, or the remote share is below about a fifth |
| Works councils will accept technical enforcement | DPOs and works council members say enforcement in the product plus audit access would satisfy them | They require something the design can't provide, such as no individual data at all |
| Behaviour change can be measured without individual scores | Analytics leads can work with territory or team keys and accept cohort analysis | Analytics leads say only rep-level joins would convince leadership |
| Buyers can wait for evidence | Buyers say a pilot result within a quarter, or a baseline from historical calls, would be enough for renewal | Buyers need outcome evidence before the next renewal that the design can't produce in time |

## Simulated signals to check

These are the three persona claims that most need confirming. Listen for whether real people say something similar without prompting.

1. **Credibility of feedback (Rachel Okafor, manager):** "the first rep who says 'that's not how I actually sell' is right." Check whether face-to-face coverage really undermines trust in the feedback.
2. **Evidence at renewal (Helen Marsh, buyer):** "As written, I walk into that meeting with nothing." Check what evidence buyers need and by when, because this is the blocker most likely to stop the feature.
3. **Protections as settings (Jordan Clarke, rep and works council advisor):** "If the product can be switched into surveillance mode, the works council will assume one day it will be." Check whether works councils need certain protections fixed in the product rather than configurable.
