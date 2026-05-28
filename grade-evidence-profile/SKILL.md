---
name: grade-evidence-profile
description: Develop GRADE Evidence Profiles and Summary of Findings tables for clinical consensus or guideline work from intervention or therapy literature lists, prioritizing systematic reviews, meta-analyses, network meta-analyses, and randomized controlled trials. Use when Codex must appraise efficacy and safety outcomes, rate certainty of evidence, document downgrading or upgrading judgments, or prepare consensus-ready evidence summaries using the GRADE approach.
---

# GRADE Evidence Profile

## Scope

Use this skill for intervention or therapy questions in clinical consensus development. Focus on patient-important efficacy and safety outcomes. Do not use this workflow for diagnostic test accuracy, diagnostic strategies, prognosis, qualitative evidence, or health-economic modeling unless the user explicitly asks for a limited adaptation.

Base the process on official GRADE guidance, especially the GRADE Handbook section on evidence profiles and summary of findings tables and current GRADE Book material when accessible. The Handbook notes that parts are being replaced by the GRADE Book; prefer newer official guidance when it conflicts with the Handbook.

## Workflow

1. Clarify the clinical question in PICO format:
   - Population
   - Intervention
   - Comparator
   - Setting, timeframe, and intended recommendation context
   - Consensus audience and perspective if relevant

2. Triage the literature list:
   - Prefer the highest valid synthesis that directly matches the PICO: systematic review with meta-analysis, network meta-analysis, then well-conducted RCTs.
   - Use individual RCTs when no current, directly applicable synthesis exists or when important newer trials update a review.
   - Use observational studies mainly for safety, rare harms, long-term outcomes, or when RCT evidence is unavailable.
   - Flag superseded, indirect, duplicate, retracted, preprint-only, or narrative-review-only sources.

3. Select outcomes before rating certainty:
   - Separate efficacy and safety outcomes.
   - Mark each outcome as critical, important, or not important for decision-making.
   - Prefer patient-important outcomes over surrogate outcomes; if a surrogate is used, document indirectness.
   - Keep the profile focused. For consensus work, usually include up to 7 outcomes that drive the decision.

4. Extract evidence per outcome:
   - Number of studies and participants.
   - Study design and evidence source.
   - Relative effect with confidence or credible interval.
   - Assumed baseline risk or control risk.
   - Absolute effect, preferably per 1,000 patients or another clinically natural denominator.
   - Follow-up duration.
   - Subgroup or network comparison details when applicable.

5. Rate certainty outcome by outcome:
   - Start RCT evidence at High and observational evidence at Low.
   - Consider downgrading for risk of bias, inconsistency, indirectness, imprecision, and publication bias.
   - Consider upgrading observational evidence for large effect, dose-response gradient, or plausible residual confounding that would reduce the observed effect or create an effect when none was observed.
   - Do not rate mechanically. Explain every downgrade, upgrade, and close-call judgment in footnotes.
   - Use High, Moderate, Low, or Very Low certainty.

6. Prepare the output:
   - Use `references/evidence-profile-template.md` when the user asks for a table or manuscript-ready summary.
   - Use `references/grading-checklist.md` when making or auditing certainty judgments.
   - Include a concise methods note describing literature selection, evidence hierarchy, and any assumptions.
   - State when evidence is insufficient for a GRADE profile and list the minimum missing data needed.

## Network Meta-Analysis

When the best evidence is a network meta-analysis:

- Confirm that the intervention and comparator correspond to a direct or network comparison relevant to the PICO.
- Report whether estimates are direct, indirect, or mixed network estimates.
- Assess certainty with attention to within-study bias, reporting bias, indirectness, imprecision, heterogeneity, and incoherence/intransitivity.
- Avoid treating treatment rankings alone as evidence. Prefer effect estimates and certainty ratings for clinically relevant comparisons.

## Consensus-Ready Style

Present conclusions cautiously:

- Separate certainty in evidence from recommendation strength.
- Do not make a recommendation unless the user asks for Evidence-to-Decision or consensus statement drafting.
- Use transparent footnotes instead of unsupported certainty labels.
- Identify disagreements, missing data, and assumptions that a clinical panel should explicitly resolve.

## Sources To Prefer

Use official GRADE sources first:

- GRADE Handbook: https://gdt.gradepro.org/app/handbook/handbook.html
- GRADE Book: https://book.gradepro.org/
- GRADE Working Group: https://www.gradeworkinggroup.org/

If web access is available and the user requests current guidance, check official GRADE sources before finalizing.
