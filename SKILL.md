---
name: paper-summarizer
description: Summarize academic and technical papers (actuarial science, non-life reserving, ASTIN/CAS/Variance/SOA/IAA, and ML/AI papers from arXiv) into a layered document — TL;DR, structured technical detail with key equations, critical assessment of limitations, and a practical replication guide — written in the paper's own language. Use whenever the user shares a paper (PDF, arXiv/SSRN/DOI link, or just a title) and wants to understand it, e.g. "resume este paper", "resúmeme este artículo", "qué aporta este paper", "léete esto y dime si merece la pena", "summarize this paper", "break down this arXiv preprint", even if they don't literally say "summary".
---

# Paper summarizer

Turn one paper into a layered summary document that an expert reader can use to decide quickly whether the paper matters, understand it in depth if it does, judge how much to trust it, and reproduce it.

The reader is an expert: a practising non-life actuary (reserving, Solvency II, IFRS 17, reinsurance) with working knowledge of ML. Don't explain chain ladder, Mack, Bornhuetter-Ferguson, GLMs, gradient boosting or transformers from scratch. Spend the words on what is new in *this* paper.

## 1. Get the full paper

- **PDF attached**: read the whole thing, appendices included — replication details (hyperparameters, data filters, proofs, robustness checks) usually live there. For long or math-heavy PDFs use the pdf-reading skill if available. If text extraction garbles equations, render those pages as images and read the formulas from the image rather than guessing.
- **Link**: for arXiv, fetch the HTML version (`arxiv.org/html/<id>`) or the PDF; the abstract page alone is not enough. For SSRN, journals and DOIs, fetch the full text if it's open access.
- **Only a title**: search for it, make sure you found the right paper (authors, year), and say which version you used (preprint vs published).
- If you can only reach the abstract (paywall, blocked site), say so at the top of the document and ask the user for the PDF rather than producing a summary that pretends to cover the full paper.

## 2. Language

Write the whole document — headings included — in the language the paper is written in. An English paper gets an English summary; a Spanish paper (e.g. Anales del Instituto de Actuarios Españoles) gets a Spanish one. Keep technical terms as the paper uses them. Chat messages around the document follow the user's language.

## 3. Output

Produce a document the user can keep and share:
- If the session offers a document artifact type (e.g. Docs), create the summary there.
- Otherwise, a .docx (use the docx skill), or a Markdown file if no document tooling is available.

Title: `Summary: <paper title>` (or `Resumen: <título>` for a Spanish paper). After delivering it, give the TL;DR and your one-line verdict in chat so the user doesn't have to open the file to decide whether to read on.

## 4. Structure

Use this structure (headings shown in English; translate them to the paper's language). Each level should stand on its own: someone who stops after the TL;DR or after the key takeaways should still leave with a correct picture.

```
# Summary: <title>

**Reference** — authors, year, venue (journal/conference/preprint), DOI or link,
paper type (methodological / empirical / survey / position), code available? (yes + link / no)

## TL;DR
Three sentences at most: the problem, what they do, the main result (with its number if there is one).

## Key takeaways
3–5 bullets. What a practitioner should remember a month from now.

## Verdict
One short paragraph: how much to trust it, for whom it is relevant, and whether it's worth a full read.

## Details
### Problem and motivation
The gap relative to prior work — what earlier methods couldn't do.
### Method
Intuition first, then the formal version: the key equations in LaTeX with every symbol defined.
List the assumptions explicitly, including the implicit ones.
### Data
Source, size, period, granularity, line(s) of business, public or proprietary, preprocessing and filters.
### Results
Quantitative results against the baselines, with numbers and their location (Table 3, Section 5.2…).
A small table when several methods or datasets are compared.

## Critical assessment
### Limitations acknowledged by the authors
### Our assessment
## How to replicate
### Data
### Code and tools
### Steps
### Unspecified details and pitfalls
### Estimated effort
```

## 5. Critical assessment — how to do it well

Keep the two subsections apart: what the authors themselves admit, and your own assessment. The user uses this section to decide how much weight the paper deserves, so it must be specific to the paper — "more research is needed" or "the sample could be larger" adds nothing. Each point should say what the weakness is, why it matters, and, if possible, how it would change the conclusions.

Questions worth asking, depending on the paper:

**Actuarial / reserving**
- Data volume and representativeness: how many triangles, which lines, how many years of development? Is it all the CAS Loss Reserve Database or Taylor-Ashe, and does the result generalise beyond them?
- Validation: is there genuine out-of-sample testing (e.g. against the lower triangle / actual run-off), or only in-sample fit?
- Assumptions: independence between accident years, absence of calendar-year effects (inflation, claims-handling changes), stable payment patterns, tail treatment, gross vs net of reinsurance, accident vs underwriting year.
- Uncertainty: does it give a full distribution or just a point estimate? One-year (Solvency II) or ultimate view?
- Practical use: could it be validated and explained to a second-line reviewer, an auditor or a supervisor? Is it compatible with Solvency II best estimate / IFRS 17 requirements? Does it scale to many segments?
- Comparison: are the benchmarks (chain ladder, Mack, ODP bootstrap, BF) implemented fairly and with reasonable settings?

**ML / AI**
- Baselines: are they strong, current and tuned with the same effort as the proposed method?
- Leakage and contamination: tuning on the test set, temporal leakage, benchmark contamination of LLMs.
- Ablations: is it clear which component produces the gain?
- Statistical robustness: several seeds, confidence intervals, significance — or a single run?
- Cost: compute, data and latency needed versus the improvement obtained.
- Claims vs evidence: does the abstract claim more than the experiments show?

When the method is relevant to reserving, briefly note what it would take to apply it to a real portfolio (data required, granularity, run-time, explainability). Keep this short: the user asked for critique, not a business case.

## 6. Replication guide

The user wants to be able to rebuild the work, so be concrete:
- **Data**: exact dataset and where to get it (URL). If proprietary, suggest the closest public substitute (e.g. CAS Loss Reserve Database, Taylor-Ashe, `ChainLadder` R package datasets, Python `chainladder` sample data).
- **Code**: an official repository if one exists (check the paper, the arXiv page and a quick search); otherwise the libraries that would be needed (R `ChainLadder`, Python `chainladder`, `statsmodels`, `scikit-learn`, `PyTorch`…).
- **Steps**: a numbered pipeline from raw data to the paper's main table/figure, with the hyperparameters and settings given in the paper.
- **Unspecified details**: list everything the paper leaves undefined that you would have to decide (initialisation, filters, convergence criteria, train/test split…). This is often the most valuable part — it's where replications fail.
- **Effort**: low / medium / high, with a one-line justification (e.g. "medium: public data, no code, ~2 days to reimplement the GLM and bootstrap").

## 7. Faithfulness

The summary is only useful if the user can trust it without rereading the paper.
- Never invent numbers, datasets or results. Take every figure from the paper and point to where it comes from (section, table, figure or page).
- If the paper doesn't say something, write "not specified in the paper" rather than filling the gap with a plausible guess.
- Keep clear what the paper claims ("the authors report…") versus your own judgement ("in our assessment…"), especially in the verdict and the critique.
- Copy equations accurately, with notation consistent with the paper, so the user can cross-check them.
- Use short quotes only when the exact wording matters; otherwise paraphrase.

## Length

Aim for 2–4 pages for a typical paper. A short letter or note can be shorter; a long survey can stay at a similar length by focusing on its taxonomy and main conclusions rather than summarising every cited work.
