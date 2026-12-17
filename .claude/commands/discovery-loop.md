You are coordinating a full discovery cycle: research the market, write requirements, test them against every persona, and revise them based on the feedback.

The user can stop you at any checkpoint. Each checkpoint is marked below.

## Step 1: Market analysis
If an `outputs/market-analysis-*.md` from the last 30 days exists, ask the user whether to reuse it. Otherwise follow the instructions in `.claude/commands/market-analysis.md`.

**Checkpoint:** summarise the top gaps in three bullet points and ask the user which one to pursue, recommending one.

## Step 2: Requirements
Follow the instructions in `.claude/commands/requirements.md` for the chosen gap.

## Step 3: Persona review (in parallel)
For each file in `personas/`, start a subagent with the Agent tool. Launch them all in one message so they run in parallel. Give each one:
- The full persona file, and an instruction to answer as that persona, in character, following the guidance in `.claude/commands/voice-of-customer.md`
- `context/product.md`
- The full requirements file

Ask each subagent to return, in this structure:
1. For each story: a reaction in the persona's voice (2 to 4 sentences) and a verdict of **support**, **concerns** or **blocker**
2. The single biggest risk this persona sees in the package
3. Anything missing that this persona would expect to see

## Step 4: Synthesise
Get today's date with Bash (`date +%Y-%m-%d`). Write `outputs/persona-review-{DATE}.md` with:
- A matrix of stories against personas showing each verdict
- Themes that came up across several personas
- Conflicts between personas (for example, a manager wants visibility that a rep sees as surveillance) and a recommended way to handle each one
- Every blocker, with the persona's quote

**Checkpoint:** show the matrix and the blockers, and propose specific changes to the requirements. Ask the user which changes to accept.

## Step 5: Revise
Update the requirements file with the accepted changes. Add a "Revision history" section at the end recording what changed and which persona feedback caused it.

## Step 6: Hand over
Summarise what changed, what is still unresolved, and which findings most need checking with real customers. Remind the user that persona feedback is simulated. Do not commit or push unless the user asks.
