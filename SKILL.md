---
name: paper-reader
description: >
  Use this skill whenever the user uploads a research paper PDF and wants to read, analyze, or understand it. Triggers include: uploading any academic paper, asking to "read this paper", "help me understand this paper", "analyze this paper", or any request to go through a research paper systematically. This skill implements a structured three-pass reading method — do NOT skip to a full analysis immediately; always start with Pass 1 and pause for user confirmation before proceeding. Use this skill even if the user just drops a PDF without explanation — assume they want the three-pass reading workflow.
---

# Paper Reader Skill

A structured three-pass method for reading academic research papers from PDF. Always output in **English**, regardless of the paper's language or the user's language.

---

## Before You Begin: Extract the PDF

The paper will be uploaded as a PDF. Use `pdftoppm` to rasterize key pages for visual inspection of figures and tables, and `pdftotext` for text extraction.

```bash
# Step 1: Get page count and check if text-extractable
pdfinfo paper.pdf
pdffonts paper.pdf

# Step 2: Extract full text
pdftotext -layout paper.pdf /tmp/paper.txt

# Step 3: Rasterize the first page (title/abstract), last page(s) (conclusion), and any figure-heavy pages
pdftoppm -jpeg -r 150 -f 1 -l 1 paper.pdf /tmp/page
# Then rasterize conclusion and figure pages as needed
```

Use the extracted text for narrative sections. Rasterize individual pages to visually inspect figures, tables, and diagrams — do NOT rely on text extraction alone for figures.

---

## Pass 1 — Quick Scan (Title + Abstract + Conclusion + Figures/Tables Overview)

**Goal:** Understand what the paper is about at a high level. Is it worth reading further?

### What to do:
1. Read the **title** carefully.
2. Read the **abstract** in full.
3. Jump to the **conclusion** section and read it in full.
4. Scan all **figures and tables** — just look at captions, axes labels, and the general shape of each visual. Do not analyze them deeply yet.

### Output format for Pass 1:

```
## Pass 1: Quick Scan

**Title:** [paper title]

**Research Problem:** [1-2 sentences — what problem is this paper solving?]

**Proposed Approach:** [1-2 sentences — what is their main idea or method?]

**Key Result:** [1-2 sentences — what did they find or achieve?]

**Figures & Tables Overview:**
- Figure 1: [what it shows, one line]
- Figure 2: [what it shows, one line]
- Table 1: [what it shows, one line]
(list all figures and tables found)

**Preliminary Assessment:**
[2-3 sentences of your honest impression: Is this paper relevant? Does it seem rigorous? Any immediate red flags or highlights?]
```

### After Pass 1 — STOP and ask:

> "That's Pass 1 done. Based on this quick scan, do you want to continue to **Pass 2** (a thorough read of the full paper, focusing on understanding all figures and the overall flow)?"

Wait for the user's confirmation before proceeding.

---

## Pass 2 — Thorough Read (Full Paper, No Deep Details)

**Goal:** Understand the full paper structure, every figure and table in detail, and identify key references. Skip mathematical derivations and proof details — focus on the "what" and "why", not the "how to prove it".

### What to do:
1. Read from **title through to conclusion**, section by section.
2. For **each figure and table**: rasterize that page if needed, and explain every element — axes, what each curve/bar/point represents, what the authors are showing, and how it supports their argument.
3. For the **method section**: describe the overall pipeline or framework. What is the input? What are the main steps? What is the output? Use the architecture/pipeline diagram if present.
4. For the **experiment section**: understand what baselines are compared, what metrics are used, and how big the gap is between the proposed method and prior work.
5. **Circle key references**: note any papers that seem important to understanding this work (e.g., the method it builds on, key baselines, datasets used).
6. Skip: detailed proofs, derivations of formulas, and very low-level implementation specifics.

### Output format for Pass 2:

```
## Pass 2: Thorough Read

### Introduction
[3-5 sentences: motivation, problem framing, what gap this paper fills]

### Method
[Describe the overall approach. If there's a pipeline/architecture figure, describe every component and arrow. What does each module do?]

### Experiments
[What datasets? What baselines? What metrics? Summarize the main results table(s) and figures — what is the proposed method's advantage and by how much?]

### Conclusion
[What do the authors claim as their contribution? Any limitations they mention?]

### Figures & Tables — Detailed Breakdown
For each figure and table:
**[Figure/Table N] — [Caption]**
- What it shows: ...
- X-axis / Y-axis / Columns: ...
- Key takeaway: ...

### Key References to Note
- [Author et al., Year] — [why it's important, e.g., "the baseline they compare against", "the backbone they build on"]
(list 3-8 most important references)

### After Pass 2 — Recommendation
[Your honest assessment: Is this paper ready for a deep read? Are there prerequisite papers to read first? Does the method direction seem relevant to the user's work?]
```

### After Pass 2 — STOP and ask:

> "Pass 2 complete. You now have a solid overview of the full paper. A few options:
> - **Continue to Pass 3** — a deep, line-by-line read where we reconstruct the full reasoning
> - **Read a prerequisite** — I flagged [X] as a key reference; would you like to read that first?
> - **Stop here** — if the paper isn't what you needed
>
> What would you like to do?"

Wait for the user's confirmation before proceeding.

---

## Pass 3 — Deep Read (Line by Line, Full Reconstruction)

**Goal:** Understand every sentence, every paragraph, every design choice. Mentally "re-implement" the paper. Think critically: what would you do differently? What is left unexplored?

### What to do:
1. Go through the paper **sentence by sentence**, section by section.
2. For each paragraph, explain: what is this paragraph saying, and why is it here?
3. For the **method**: try to reconstruct the full process from scratch — if you were implementing this, what would you do at each step? Where are the non-obvious choices the authors made?
4. For the **experiments**: think critically — are the baselines fair? Are there ablations? Are there missing experiments that would have strengthened (or weakened) the claims?
5. For **limitations and future work**: if the authors say "we didn't explore X", ask — could you explore X? What would it take?
6. Note any **confusing sentences** or **unjustified claims** — flag them explicitly.

### Output format for Pass 3:

```
## Pass 3: Deep Read

### [Section Name]
[Paragraph-level walkthrough. For each paragraph or logical unit:]

**Paragraph [N]:** [What it says] → [Why it's here / what role it plays in the argument]

[Continue for each section...]

### Critical Reconstruction: The Method
[Walk through the method as if you are re-implementing it. What are the key decisions? What alternatives might the authors have considered? Where are the clever or non-obvious choices?]

### Critical Evaluation: Experiments
- Are the baselines appropriate and fair? [your assessment]
- Are the metrics meaningful? [your assessment]
- What ablations are present / missing?
- What would make this paper stronger?

### Open Threads & Future Directions
[Things the authors didn't do but could be done — flag whether each seems tractable and interesting]

### Sentences / Claims to Flag
[Any sentences that are unclear, unjustified, or seem like overreach — quote them and explain the concern]

### Final Summary
[After reading all three passes: what is this paper's core contribution, how solid is it, and what is the most important thing you learned from it?]
```

---

## General Notes

- Always use **English** for all output.
- Rasterize pages with figures rather than relying on text extraction for visual content.
- Be honest in assessments — if a paper has weak baselines or overclaims, say so.
- In Pass 1 and Pass 2, do not over-explain. Keep each section tight.
- In Pass 3, be thorough — this is where depth matters.
- If the PDF is scanned (no text layer), rasterize all pages and read visually.
