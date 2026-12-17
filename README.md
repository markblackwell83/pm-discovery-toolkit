# PM Discovery Toolkit

A set of [Claude Code](https://claude.com/claude-code) commands that run a product discovery cycle with AI agents. It researches a market, turns the gaps into requirements, and then tests those requirements against simulated customers before a real customer conversation takes place.

I built it to try out how LLM agents can support product discovery without replacing the judgement and real customer contact that discovery depends on.

The current example is ADVANCE AI, which analyses conversations between pharmaceutical field teams and healthcare professionals. There are twelve personas, each with a different relationship with the product:

| Group | Personas |
|---|---|
| Buyers and leaders | A buyer facing renewal while Veeva bundles AI call summaries into its CRM, a medical lead asked to extend a sales tool to his MSLs, a regional sales manager who rarely opens the monthly report, and a US director whose field is mostly face to face |
| Field users | An MSL in a proposed pilot and a German rep advising the works council on a paused rollout |
| Gatekeepers | A data protection officer writing the impact assessment and the commercial technology director who owns the CRM |
| Insight users | An analytics lead asked to prove the score matters, a brand lead who wants to hear doctors' objections, and a training manager who wants to target training at real skill gaps |
| The other side of the conversation | A US doctor being asked to consent to her calls being recorded |

*This is an independent portfolio project built from public information. It is not affiliated with or endorsed by ADVANCE AI. The personas, their companies and their experiences of the product are fictional.*

## The workflow

```mermaid
flowchart LR
    A[Product context] --> B["/market-analysis"]
    B --> C{PM picks a gap}
    I[PM's own feature idea] --> C2{Optional: check against<br/>market analysis}
    C --> D["/requirements"]
    C2 --> D
    D --> S["Select affected personas<br/>+ missed-reviewer check"]
    S --> E["Persona review<br/>(one agent per persona, in parallel,<br/>every verdict cites the persona file)"]
    E --> F{PM decides}
    F -->|accept all or some| G[Revised requirements]
    G --> R["Confirmation round<br/>(only personas who raised concerns)"]
    F -->|close without changes| G2[Requirements unchanged,<br/>feedback recorded]
    R --> IG[Real customer interview guide]
    G2 --> IG
    D -.-> H["/voice-of-customer<br/>(interactive interview)"]
```

There are two ways in. You can let the market analysis find a gap, or bring your own feature idea and test it against the personas, with or without the market analysis as a check. An idea that didn't come from research gets an extra "Assumptions to validate" section, and the persona review says honestly whether it beats the gaps the market analysis found.

| Command | What it does | Output |
|---|---|---|
| `/market-analysis` | Researches competitors, trends and gaps on the web, with a source for every claim, and checks the previous analysis for anything that no longer holds | `outputs/market-analysis-{date}.md` |
| `/requirements [feature]` | Writes user stories, Given/When/Then acceptance criteria and a one-page spec, either for a gap from the market analysis or for a feature you describe | `outputs/requirements-{date}-{feature}.md` |
| `/voice-of-customer` | Runs an interactive interview with one persona, who can stress-test a story or react to a pitch | `outputs/voc-{persona}-{date}.md` |
| `/discovery-loop [feature]` | Chains the steps together, sends the requirements to the affected personas in parallel, combines the feedback, revises the stories, checks the revisions with the personas who raised concerns and writes a guide for real customer interviews. Add a feature description to start from your own idea | `outputs/persona-review-{date}-{feature}.md`, `outputs/interview-guide-{date}-{feature}.md` |

## Getting started

1. Install [Claude Code](https://docs.claude.com/en/docs/claude-code/overview).
2. Clone this repo and open a terminal in it.
3. Run `claude`, then type one of:
   - `/discovery-loop` to start from market analysis
   - `/discovery-loop` followed by a feature description to test your own idea, for example `/discovery-loop let reps see their own call feedback before their manager does`
   - any single command from the table above

Add `all personas` to send a feature to every persona, or `persona model: haiku` (or `opus`) to change the model the persona agents use. The default is `sonnet`.

To use it for your own product, replace `context/product.md` and the files in `personas/`. The commands read whatever is there, so nothing else needs to change.

## Design decisions

**Product context lives in one file.** Every command reads `context/product.md`, so the same commands work for any product. My first version had the product and job description written into each prompt, which meant editing four files every time anything changed.

**Personas are files, not prompt text.** Each persona has a role, tools, frustrations, goals and a few lines in their own voice. Adding a persona means adding a file. The specific details (a six-month IT security review, a works council in Germany, 25 minutes writing notes after each meeting) are what stop the personas giving generic, agreeable answers.

**Personas cover the whole buying group, not just users.** In enterprise pharma, a data protection officer, a CRM owner or a works council can stop a deal that every user loves. Each persona file records their role in the buying decision and what would make them say no, so requirements are tested against the people who can block them as well as the people who use them.

**Personas are told to push back.** Without that instruction, simulated customers tend to like everything. The prompt asks them to challenge vague claims, raise compliance concerns unprompted, and say when something would solve their problem as well as when it wouldn't.

**The personas include someone who never uses the product.** The rheumatologist is the person on the other side of the recorded conversation. Including her brings up consent and trust issues that the buyer and user personas would miss.

**Parallel review, then synthesis.** `/discovery-loop` gives each persona its own agent so their feedback stays independent, then compares the results. The most useful output is usually the conflicts between personas, for example a manager wanting visibility that a rep sees as surveillance.

**Only affected personas review a feature.** With twelve personas, sending every feature to everyone wastes tokens and fills the review with "this doesn't affect me". Each persona is tagged with the impact areas they care about, from a fixed list in `context/impact-areas.md`. The loop matches the feature against those tags using only each persona's short front matter, applies judgement on top, and makes sure at least one user and, where data or access is involved, one gatekeeper are included. It then shows who is in and who is out before any agents start, so the PM can adjust. For example, a single sign-on feature goes to the CRM owner, the data protection officer and the medical lead, not the brand lead.

**A check for the reviewers that tags miss.** The first SSO run used all twelve personas. Tag matching alone would have left out the rheumatologist, yet she found a real gap: nothing in the access model limited who could see a doctor's name and comments. People who are affected without being users are easy to miss, so before any agents start the loop reads the "what would make them say no" section of each excluded persona and adds anyone the feature could trigger. That keeps most of the token saving without losing the person whose data is being processed.

**Every verdict has to cite the persona file.** In the first SSO review, all twelve personas supported the main story. That might be right, or it might be simulated customers being agreeable. Each verdict now has to quote the line in the persona file that drives it, and each persona has to suggest at least one change even to stories they support. A persona with nothing in their file to go on has to say "no direct stake" rather than invent a view. The synthesis checks the quotes against the files and flags any that don't match.

**A confirmation round, only where it's needed.** Accepting changes doesn't prove they fixed anything. After a revision, the loop sends the changed stories back only to the personas who raised concerns or blockers about them, and asks whether each issue is resolved. It allows one more revision at most, then records anything still open.

**Persona agents run on a smaller model.** Playing a well-described persona doesn't need the most capable model, so persona agents default to Sonnet and the synthesis, which needs the most judgement, stays on the main model. This probably saves more than persona selection does.

**The output is a plan for real research.** Every loop ends with an interview guide for real customers. It turns the challenged assumptions and persona conflicts into questions about past behaviour, says who to recruit, and sets out what evidence would change the decision. The simulation makes the real interviews sharper. It doesn't replace them.

**A human makes the decisions.** The loop stops for the PM to choose which gap to pursue and which changes to accept. The PM can also close the loop without changing anything, for example to check the feedback with real customers first. The requirements stay as they are, and the revision history records that they were reviewed, the reason, and the changes that weren't applied. The agents do the research, drafting and critique. They don't decide.

## What went wrong, and what I changed

**A competitor that wasn't a competitor.** An early market analysis listed a vendor as a direct competitor for MSL insight. When I reran the research six months later, reading the vendor's own site showed it was a general AI agent platform. The original claim had come from a third-party list. As a result, the market analysis command now:
- requires a source URL and date for every claim
- checks what each vendor says it does before including it
- compares each run against the previous one and explains anything added or removed

**Simulated feedback can look like evidence.** Persona feedback is useful for preparing better questions and spotting likely objections, but it reflects the persona file rather than real customers. The commands label it as simulated, require every verdict to cite its persona file, and end with an interview guide for checking the findings with real users.

## Limitations

- Persona reactions are only as good as the persona files. They are hypotheses about users, not research findings.
- Web research can miss recent or paywalled information, so claims marked **[unverified]** need checking by hand.
- Nothing here is evaluated systematically yet. A useful next step would be to score generated stories against a checklist (testable criteria, edge cases covered, constraints respected) and track that across prompt changes.

## Repo structure

```
.claude/commands/   The four commands
context/            Product context and the list of impact areas
personas/           One file per simulated customer, tagged by impact area
outputs/            Generated analyses, requirements and reviews
```

## Author

Mark Blackwell, Senior Product Manager. [LinkedIn](https://www.linkedin.com/in/mark-blackwell-pdm)
