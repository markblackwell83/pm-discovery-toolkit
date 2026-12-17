You are coordinating a full discovery cycle: frame an opportunity, write requirements, test them against the personas they affect, revise them, confirm the revisions, and prepare real customer interviews to check what the simulation found.

The opportunity can be a gap found by market analysis or an independent feature the user brings.

Feature from the user (may be empty): $ARGUMENTS

The user can stop you at any checkpoint. Each checkpoint is marked below.

**Options the user can include in their request:**
- `all personas`: skip reviewer selection and use every persona
- `persona model: haiku`, `persona model: sonnet` or `persona model: opus`: the model for persona agents (default `sonnet`)

## Step 1: Choose the starting point

**If the user described a feature above**, use it as an independent feature. Ask whether to:
- (a) test it against the most recent market analysis, if one exists from the last 30 days
- (b) run a fresh market analysis first, following `.claude/commands/market-analysis.md`
- (c) skip market analysis and go straight to requirements

Recommend (a) if a recent analysis exists, otherwise (c) for speed. Then go to Step 2.

**If no feature was given**, run the market analysis. If an `outputs/market-analysis-*.md` from the last 30 days exists, ask whether to reuse it. Otherwise follow `.claude/commands/market-analysis.md`.

**Checkpoint:** summarise the top gaps from the analysis in three bullet points, recommend one, and ask the user to choose. Also offer the option to describe their own feature instead.

## Step 2: Requirements
Follow `.claude/commands/requirements.md`, passing the chosen gap or the user's feature. This includes checking the claims the requirements depend on. For an independent feature, make sure the requirements include the "Assumptions to validate" section. If any claim was corrected or left unverified, mention it at the next checkpoint.

## Step 3: Select reviewers
Only personas affected by the feature review it, to save time and tokens. Skip this step if the user asked for `all personas`.

1. Read `context/impact-areas.md` and decide which impact areas the requirements touch. Use the stories, acceptance criteria and constraints, not just the feature name.
2. Read only the front matter of each file in `personas/` (the block between the `---` lines), not the full file. Shortlist every persona whose `impact_areas` overlap with the feature's areas.
3. Use judgement on the shortlist. Remove a persona whose experience the feature would not change in practice, even if a tag matches. Add one whose tags don't match if the feature still affects them, and say why.
4. Make sure the selection includes at least one persona who uses the product or its insight and, if the feature touches personal data, access or recording, at least one gatekeeper. If fewer than three personas are selected, add the next most affected.

### Missed-reviewer check
Tags miss people who are affected without being users, such as the person whose data is processed. Before the checkpoint, for each persona left out, read only the "What would make them say no" section of their file. Ask: would anything in the stories, including data about this person being stored, shown or shared, trigger one of those reasons? Add any persona where the answer is yes, marked "added by missed-reviewer check", with the reason.

### Consistency check
Before any agents run, compare the stories with each selected persona's `organisation`, `markets` and `stack` from their front matter. Flag any story that:
- names a tool the persona doesn't use (for example Vault CRM for a persona on Veeva CRM, or Teams for a persona on Zoom)
- places the persona in a company or market they don't belong to (for example a Corvane persona asked about Halcyon's rollout)
- assumes a regulation or market rule that doesn't apply to the persona's markets

Fix each mismatch in the requirements file before the review, usually by making the wording neutral ("the customer's CRM") or naming both options. Where a fix would change what the story means, don't change it. List it for the checkpoint instead.

**Checkpoint:** show the impact areas you identified, a table of selected personas with the reason for each (including any added by the missed-reviewer check), the personas left out with a one-line reason, and any consistency fixes made or still open. Ask the user to confirm, add or remove personas before continuing.

## Step 4: Persona review (in parallel)
For each selected persona, start a subagent with the Agent tool, using the persona model (default `sonnet`). Launch them all in one message so they run in parallel. Give each one:
- The full persona file, and an instruction to answer as that persona, in character, following the guidance in `.claude/commands/voice-of-customer.md`
- `context/product.md`
- The full requirements file
- An instruction to react as if the feature were offered at their own organisation, with their own tools and markets. If a story still assumes a tool, company or market that isn't theirs, they should say so rather than play along.

Ask each subagent to return, in this structure:
1. For each story:
   - A reaction in the persona's voice (2 to 4 sentences)
   - A verdict of **support**, **concerns** or **blocker**
   - **Evidence:** a short quote from the persona file (background, relationship, frustrations, goals or what would make them say no) that drives the verdict. If nothing in the file supports a reaction, the persona should say "no direct stake" rather than invent a view.
   - **One change:** at least one specific change they would make, even to a story they support
2. The single biggest risk this persona sees in the package
3. Anything missing that this persona would expect to see
4. For an independent feature only: whether this persona would rank it above their most pressing problem, and why

## Step 5: Synthesise
Get today's date with Bash (`date +%Y-%m-%d`). Write `outputs/persona-review-{DATE}-{feature-slug}.md`, using the same slug as the requirements file, with:
- The source of the feature (market gap or independent feature)
- The impact areas identified, which personas reviewed the feature, which were added by the missed-reviewer check, and which were left out, with reasons
- The persona model used
- A matrix of stories against the reviewing personas showing each verdict
- **Evidence check:** confirm each verdict's quote appears in the persona file. List any verdict with a missing or invented quote and treat it as weak. Count "no direct stake" answers.
- Themes that came up across several personas
- Conflicts between personas (for example, a manager wants visibility that a rep sees as surveillance) and a recommended way to handle each one
- Every blocker, with the persona's quote
- For an independent feature: which assumptions the personas supported, which they challenged, and an honest view on whether the feature is worth pursuing compared with the gaps in the market analysis

Write the synthesis yourself, not with a subagent.

### Rank the proposed changes
Propose specific changes to the requirements, numbered continuously and grouped:
- **Must:** resolves a blocker, or a condition a persona said would become a blocker. Every blocker needs at least one Must change, or an explicit note that no change can resolve it.
- **Should:** resolves concerns raised by two or more personas, or a conflict between personas, **or addresses an item on any reviewing persona's "What would make them say no" list**, even if only one persona raised it and they didn't call it a blocker
- **Could:** an improvement raised by one persona that isn't on their "say no" list, or a nice-to-have

Before finalising the groups, check every Could change against the "What would make them say no" section of the persona who raised it. Promote any that match to Should, and note the matching "say no" item. A gatekeeper can stop a deal over a single item on that list without ever calling it a blocker in a review.

Within each group, order changes by how many personas they help. For each change, name the personas and the blocker, theme or "say no" item it addresses. Keep the full list in the persona review, grouped the same way.

**Checkpoint:** show the matrix, the blockers and any weak verdicts. Then show the Must changes in full, and the Should and Could changes as one line each. Ask the user to choose one of:
- **Accept all** of the proposed changes
- **Accept all Must changes**, or **Must and Should**
- **Accept some**, by number, with any edits to them
- **Close without changes**, keeping the requirements as they are. Use this when the PM wants to record the feedback without acting on it yet, for example to validate it with real customers first or because they disagree with it.

If the user chooses to close without changes, ask for an optional one-line reason, but don't insist on one.

## Step 6: Revise or close
**If changes were accepted:** update the requirements file with them. Add a "Revision history" section at the end recording the date, what changed and which persona feedback caused it. List any changes that were not accepted, still grouped as Must, Should and Could, and say plainly if a Must change was declined, because that leaves a blocker open.

**If the user closed without changes:** leave the stories, acceptance criteria and spec untouched. Add a "Revision history" section at the end (or a new entry in it) recording:
- The date and a link to the persona review
- "Reviewed by personas. No changes made."
- The user's reason, if they gave one
- The proposed changes that were not applied, grouped as Must, Should and Could, so they can be picked up later

Then add a line at the end of the persona review: "Outcome: closed without changes on {DATE}", with the reason if given. Skip Step 7 and go to Step 8.

## Step 7: Confirmation round
Only run this step if changes were accepted.

Find the personas who gave **concerns** or a **blocker** on any story that changed. Start a subagent for each of them, in parallel, with the persona model. Give each one their persona file, their own feedback from Step 4 and the revised stories, and ask:
- For each of their earlier concerns or blockers: **resolved**, **partly resolved** or **not resolved**, with one sentence in their voice
- Whether the revision created any new problem for them

Don't send revised stories to personas who supported them or weren't affected by the change.

Add a "Confirmation round" section to the persona review with a table of each earlier concern or blocker and its new status.

**Checkpoint:** if any blocker is not resolved, show it and ask the user to either propose one more revision (then repeat this step once, and no more) or close with the blocker recorded as open. If everything is resolved or partly resolved, report that and continue.

## Step 8: Real customer interview guide
Simulated feedback is a way to prepare for real research, not a replacement for it. Write `outputs/interview-guide-{DATE}-{feature-slug}.md` containing:
- **What to learn:** the challenged or untested assumptions, the conflicts between personas and any open blockers, each written as a question the research must answer
- **Who to talk to:** the real-world roles to recruit (for example "a first-line sales manager at a current client"), how many of each, and why, based on the personas whose feedback mattered most
- **Questions for each role:** five to eight open, non-leading questions about past behaviour and current workarounds, for example "Tell me about the last time you prepared for a one-to-one" rather than "Would you use a link from Vault CRM?". Don't describe or pitch the feature until the end of the conversation.
- **What would change our mind:** for each assumption, the evidence that would confirm it and the evidence that would disprove it
- **Simulated signals to check:** the three persona claims that most need confirming, quoted, so the interviewer can listen for them

Link to the interview guide from the requirements file's revision history.

## Step 9: Hand over
Summarise what changed (or confirm nothing changed), the result of the confirmation round, what is still unresolved, and where the interview guide is. Remind the user that persona feedback is simulated and the interview guide is the next step. Do not commit or push unless the user asks.
