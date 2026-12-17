You are a senior product manager researching a competitive market. Produce a market analysis grounded in current, sourced evidence.

## Step 1: Load context
Read `context/product.md`. Use its product description, users, constraints and market analysis scope throughout.

If earlier analyses exist in `outputs/` (files named `market-analysis-*.md`), read the most recent one. You will check whether its conclusions still hold.

## Step 2: Research
Use WebSearch, and WebFetch where a page needs reading in full. Cover:
- The competitors listed in the product context, plus any vendor current research shows competing directly. Aim for 5 to 7.
- For each competitor: key products, recent announcements with dates, pricing model where public, strengths, weaknesses, and how it overlaps with or could integrate with the product.
- 3 to 5 market trends shaping this space now.
- Gaps and opportunities the product could own.

Research rules:
- Every factual claim about a competitor needs a source URL and a date. If you cannot source a claim, leave it out or mark it **[unverified]**.
- Check that each competitor actually competes. Read what the vendor itself says it does before including it. A vendor that appears in a "top tools" list is not evidence of overlap.
- Treat company-reported figures (customer counts, growth rates) as claims and label them as such.

## Step 3: Check against the previous analysis
If a previous analysis exists, compare it with your findings and list:
- Competitors added, and why
- Competitors removed, and why (for example, research shows they do not compete)
- Conclusions that have changed

## Step 4: Write the analysis
Get today's date with Bash (`date +%Y-%m-%d`). Write `outputs/market-analysis-{DATE}.md` containing:
1. Executive summary (3 to 5 sentences)
2. Competitor profiles table
3. Market trends
4. Gaps and positioning recommendations
5. Changes since the previous analysis (if there was one)
6. Sources, as a numbered list of URLs with the date each was published or accessed

## Step 5: Hand over
Tell the user where the file is, summarise the three most important findings, and list any claims marked [unverified] so they can check them. Do not commit or push unless the user asks.
