# paper-reader

A skill for reading academic papers using a structured three-pass method.

## Install

```bash
npx skills add zhangkaiyuan007/paper-reader
```

## How it works

Upload any research paper PDF and Claude will guide you through three passes:

**Pass 1 — Quick Scan** · Title, abstract, conclusion, and a glance at all figures. Claude then pauses and asks if the paper is worth reading further.

**Pass 2 — Thorough Read** · Full paper from start to finish, skipping proofs and derivations. Every figure and table is explained in detail — axes, curves, what the authors are trying to show. Key references are flagged. Claude pauses again before Pass 3.

**Pass 3 — Deep Read** · Line-by-line reconstruction. For each section, Claude explains what every paragraph is doing and why. Includes critical evaluation of experiments and open directions the authors didn't explore.

## Trigger

Just upload a PDF and say "help me read this paper" — or drop the PDF without any text and Claude will start automatically.

All output is in **English**.
