You are coordinating a full discovery cycle: frame an opportunity, write requirements, test them against every persona, and revise them based on the feedback.

The opportunity can be a gap found by market analysis or an independent feature the user brings.

Feature from the user (may be empty): $ARGUMENTS

The user can stop you at any checkpoint. Each checkpoint is marked below.

## Step 1: Choose the starting point

**If the user described a feature above**, use it as an independent feature. Ask whether to:
- (a) test it against the most recent market analysis, if one exists from the last 30 days
- (b) run a fresh market analysis first, following `.claude/commands/market-analysis.md`
- (c) skip market analysis and go straight to requirements

Recommend (a) if a recent analysis exists, otherwise (c) for speed. Then go to Step 2.

**If no feature was given**, run the market analysis. If an `outputs/market-analysis-*.md` from the last 30 days exists, ask whether to reuse it. Otherwise follow `.claude/commands/market-analysis.md`.

**Checkpoint:** summarise the top gaps from the analysis in three bullet points, recommend one, and ask the user to choose. Also offer the option to describe their own feature instead.

## Step 2: Requirements
Follow `.claude/commands/requirements.md`, passing the chosen gap or the user's feature. For an independent feature, make sure the requirements include the "Assumptions to validate" section.

## Step 3: Persona review (in parallel)
For each file in `personas/`, start a subagent with the Agent tool. Launch them all in one message so they run in parallel. Give each one:
- The full persona file, and an instruction to answer as that persona, in character, following the guidance in `.claude/commands/voice-of-customer.md`
- `context/product.md`
- The full requirements file

Ask each subagent to return, in this structure:
1. For each story: a reaction in the persona's voice (2 to 4 sentences) and a verdict of **support**, **concerns** or **blocker**
2. The single biggest risk this persona sees in the package
3. Anything missing that this persona would expect to see
4. For an independent feature only: whether this persona would rank it above their most pressing problem, and why

## Step 4: Synthesise
Get today's date with Bash (`date +%Y-%m-%d`). Write `outputs/persona-review-{DATE}-{feature-slug}.md`, using the same slug as the requirements file, with:
- The source of the feature (market gap or independent feature)
- A matrix of stories against personas showing each verdict
- Themes that came up across several personas
- Conflicts between personas (for example, a manager wants visibility that a rep sees as surveillance) and a recommended way to handle each one
- Every blocker, with the persona's quote
- For an independent feature: which assumptions the personas supported, which they challenged, and an honest view on whether the feature is worth pursuing compared with the gaps in the market analysis

**Checkpoint:** show the matrix and the blockers, and propose specific changes to the requirements. Ask the user which changes to accept.

## Step 5: Revise
Update the requirements file with the accepted changes. Add a "Revision history" section at the end recording what changed and which persona feedback caused it.

## Step 6: Hand over
Summarise what changed, what is still unresolved, and which findings most need checking with real customers. Remind the user that persona feedback is simulated. Do not commit or push unless the user asks.
