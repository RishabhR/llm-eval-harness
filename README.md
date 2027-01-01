# eval-harness

**How skeptical should I be when an AI interprets a document for me?**

This is a small exploratory project, not a formal benchmark. Treat what follows as informed guesses.

People have started taking AI answers at face value, even when the AI is interpreting a document. I wanted to know how much to trust those answers. 10-Ks, the annual reports US public companies file, suit this because they mix three challenges: figures stated directly, figures that need combining, and information conveyed in prose.

## What I tested

I gave one model, Claude Sonnet 5, 10-Ks from six software companies: Adobe, Salesforce, Microsoft, ServiceNow, Atlassian and Workday.

| Challenge | Example |
|---|---|
| Direct figures | Capital expenditures |
| Calculated figures | Subscription gross margin |
| Interpretation | What makes reported profit differ from the underlying economics? |

I checked the figures against an answer key I built. For interpretation, the model had to back each claim with a quote from the filing, and I judged whether the quote supported the claim.

## What I noticed

**Direct figures: very reliable.** There was one miss in the final run. The model had the right figure but labeled it slightly wrong, so my scorer counted it as missing.

**Calculated figures: good, once I explained the calculation.** I asked for operating lease liability and subscription gross margin. All were correct once the prompt said how to work them out. With my first prompt, only 1 of the 4 disclosed subscription margins was correct.

**Interpretation: noticeably weaker.** In the final run, 42 of 54 claims were supported by their quote. The weakest area was profitability, at 9 of 18, where numbers and interpretation mix.

**Checking that a quote exists didn't help much.** I also ran an automated check that each quote really appears in the filing. Across both analysis runs, I judged 35 claims unsupported, and 34 of them passed that check. The quote was real, but it didn't back up the claim.

## My takeaway

This is opinion: I'd trust the model more to find things than to explain them. I'd spot-check figures, and read the quote beside any interpretation.

## What this can't tell you

- **Whether the unsupported claims are false.** "Unsupported" means the quote didn't back the claim, not that the claim is wrong.
- **How it does on 48 disclosed figures.** I scored 48, but 12 were "not disclosed," and the model correctly left them blank.
- **Whether this holds elsewhere.** It's a small set, one industry and one model, and I tuned the prompts on the same filings I scored.
- **Whether another grader would agree.** I was the only one. Suggested grades were pre-filled for some claims. I read and graded every claim myself, but the suggestions may have influenced me.

## What surprised me

I found five errors in my own answer key, where the model was right.

## What I'd explore next

- Are the unsupported claims true elsewhere in the filing?
- Do the results hold on filings I haven't used yet?
- How does a small local model do?
- Would a second grader agree with me?

## How to run it

You'll need Python, an Anthropic API key, and the 10-Ks, which aren't included in this repo. Download them from EDGAR into `filings/`, then:

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-...
python -m src.run --fields extraction --prompt prompts/extraction_v2.txt \
    --model claude-sonnet-5 --out runs/my_run
python -m src.grade_extraction --run runs/my_run
```

[docs/USAGE.md](docs/USAGE.md) covers the interpretation half, file naming, labeling, metrics and cost.

To look at the evidence yourself:

- [Final run report](runs/20260828_161611/report.md) and [every graded claim](runs/20260828_161611/analysis_worksheet.csv)
- [Grading rubric](labels/analysis_rubric.md)
- [Answer key](labels/extraction_labels.csv)

Claude helped build this project.
