# Sealed-Plan Handoff Fit Test with Receptor-Model Inversion of Receiver Understanding

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Human-Centered Technologies](https://unpatentable.org/innovation/?domain=human-centered-technologies)
**Subdomain:** [Team Cognition](https://unpatentable.org/innovation/?domain=human-centered-technologies&subdomain=team-cognition)

---

### Why We Invented This Technology
Hospital patients are handed between clinicians several times a day (about 30 million US admissions a year, by my estimate), and nobody checks whether the receiving team understood what it was told. CRICO's review of 23,000 malpractice claims tied over 7,000 to communication breakdowns, with 1,744 deaths and $1.7 billion in costs over 2009-2013; a November 2025 ten-year lookback reportedly found no real drop, and claims capture only part of the harm. Hospitals are now deploying LLM-written handover notes (JMIR vol. 28, 2026, multi-hospital Taiwan study), yet a September 2026 scoping review in Nursing in Critical Care found only one randomised trial and one technology-assisted intervention among 16 studies of clinical team situation awareness. Brain synchrony also failed as a teamwork readout (Behavioral and Brain Functions, February 2026; NeuroImage study reported July 2026). What makes the gap newly addressable is behaviour- and language-based tooling: the ALMANAC dataset of action-level mental-model annotations (arXiv, June 2026) and structured state reconciliation for task handover (arXiv, August 2026). Sources: https://pubmed.ncbi.nlm.nih.gov/42638328/ ; https://link.springer.com/article/10.1186/s12993-026-00320-6 ; https://www.psypost.org/neuroscientists-find-a-teamwork-paradox-highly-synchronized-brains-perform-worse-at-complex-tasks/ ; https://arxiv.org/pdf/2606.06388 ; https://arxiv.org/pdf/2608.28907 ; https://www.hipaajournal.com/effects-of-poor-communication-in-healthcare/ ; https://bodyswaps.co/resources/blog/communication-failures-healthcare

### The Innovation
## Abstract
This system verifies handoff understanding the way a respirator is fit-tested before entering a hazard: it measures penetration, not delivery. The AI-written handoff is split into a facts layer, shown to the receiver, and an interpretive layer (timed actions, contingencies, watch-fors), of which a computed subset is briefly sealed. The receiver speaks their own plan in place of the sender's monologue. Software matches it against the sealed items and inverts a precomputed marker matrix, borrowed from air-quality receptor modelling, to infer which underlying facts were not absorbed. Mismatches appear on both clinicians' screens within seconds, while the sender is still present, and speaking time is capped at the unit's baseline.

## Background & Prior Work
I-PASS (Starmer et al., 2014) includes "synthesis by receiver", but the receiver speaks after hearing the sender's plan, so the synthesis can be parroted, and it is audited by human observers. Chang et al. (2010) showed that senders overestimate what receivers retain. LLM-drafted handoff notes (Hartman et al., 2024) have been evaluated for note quality, not for receiver comprehension.

Search found four near neighbours:
- **Receiver-driven I-PASS:** the receiver leads the handoff, with human audit ([PMC7382547](https://pmc.ncbi.nlm.nih.gov/articles/PMC7382547/)).
- **Ambient AI for OR-to-ICU handoffs:** transcripts are matched to checklist items to score completeness ([PMC13326726](https://pmc.ncbi.nlm.nih.gov/articles/PMC13326726/)).
- **Structured state reconciliation for human-AI handover:** merges system-derived and human-written accounts ([arXiv 2608.28907](https://arxiv.org/pdf/2608.28907)).
- **A receiver-synthesis gate for agent-to-human takeover:** an open research proposal ([GitHub issue](https://github.com/Unjuno/agent-interface/issues/6112)).

None of these seals plan content before the receiver speaks, selects what to test by computed derivability, or infers which facts were not absorbed from which plan items were not regenerated.

## Competitive Landscape & Strategic Edge
EHR and ambient-documentation vendors (for example Epic, Microsoft DAX Copilot, Abridge) concentrate on generating notes and summaries. Handoff programmes such as I-PASS concentrate on training and observation. Both optimise what is sent. The blind spot is that a fluent, complete AI note strengthens the appearance of transfer and removes the receiver's reason to generate anything. Completeness checkers confirm that content is in the note, not in the receiver's head. This design makes the note the measuring instrument. Sealing a short, enumerated set of slots turns open-ended omission detection, which LLM judges reportedly do poorly ([arXiv 2608.31016](https://arxiv.org/pdf/2608.31016)), into presence verification against a known list. Open publication keeps the method vendor-neutral.

## Core Concept
**Inversion.** Conventional tools make the note as complete as possible and treat reading as understanding. Here the handoff view is deliberately incomplete at the points where understanding must regenerate content, and the receiver, not the sender, voices the plan. The EHR record is never withheld; only the handoff view is sequenced.

**Layer 1: partition and derivability.** At note finalisation, before the handoff, the sender-approved AI draft is parsed into two parts:
- **Facts F:** events, data, and sender-only observations with provenance.
- **Interpretive items P_i:** severity, timed actions, if-then contingencies, watch-fors.

Each P_i receives a criticality c_i ∈ {1, 3, 10}: routine; time-critical or high-alert medication; deterioration contingency or irreversible harm. An exposure-bounded proxy, an LLM given only F, generates K = 16–32 independent plans at temperature 0.8–1.0. The derivability p_i is the fraction of plans that entail P_i according to a clinical natural-language-inference (NLI) classifier. Its binomial standard error is at most about 0.10 at K = 24. Items fall into three classes:

| Class | Range | Handling |
|---|---|---|
| Background | p_i ≥ 0.85 | Shown open; any clinician would derive it. |
| Diagnostic | 0.15 < p_i < 0.85 | Candidate for sealing. |
| Unexplained | p_i ≤ 0.15 | Shown open, tagged "rationale not in record", placed first on the sender's talk list. |

The unexplained class is the analogue of residual mass in a filter mass-closure check: the recorded facts cannot account for the plan, which signals tacit sender knowledge.

**Layer 2: marker matrix.** Up to J = 6 key facts per patient are chosen, prioritising sender-only observations and recent changes. The proxy is re-run with each fact j removed:
- F_ij = max(0, p_i(all facts) − p_i(without fact j))
- b_i = p_i with all key facts removed

F plays the role of the source-profile matrix in chemical mass balance (CMB). Item i is a marker species for fact j when F_ij ≥ 0.3, and it works like a secondary pollutant that forms only if its precursor was taken up. The seal set maximises Σ c_i·H(p_i), where H is binary entropy, subject to three constraints:
- at most 4 sealed items per patient;
- at least one sealed marker for every key fact that supports an item with c_i ≥ 3;
- expected receiver speaking time no greater than T_budget, the unit's configured baseline verbal handoff time.

Compute is (J + 2)·K, about 192 short generations per patient at J = 6 and K = 24, batched before handoff.

**Layer 3: session.** The receiver sees the facts, the open items, and empty slots labelled by category only, for example "2 timed actions · 1 contingency · 1 watch-for". With the sender listening, the receiver states their plan; the design target is 10–20 s per patient. The existing ambient-scribe microphone and streaming speech recognition capture it. The same utterance populates the receiver's task list, replacing manual list-writing. Each segment is classified against each sealed item:
- **MATCH:** the utterance entails the item.
- **PARTIAL:** same action with a different time, dose or threshold; the parameter difference is displayed.
- **CONFLICT:** a contradiction, such as give versus hold.
- **MISSING:** no corresponding utterance. Low-confidence matches default here, so errors cost a glance and not a missed gap.
- **NOVEL:** a receiver item absent from the sender's plan. This surfaces sender-side omissions and makes the check bidirectional.

Slots then unseal. Matches collapse to a tick. Everything else is highlighted on both devices for the sender to resolve verbally. The design fails open: any slot unseals on a spoken "show" or a tap, automatically 90 s after the patient is opened, or immediately on emergency bypass. Such items are logged "shown, not regenerated".

**Layer 4: inversion and scoring.** Let r_i = 1 for MATCH, 0.5 for PARTIAL, and 0 otherwise. The uptake u_j ∈ [0, 1] of each key fact solves:

min Σ_i w_i (r_i − b_i − Σ_j F_ij u_j)² + λ Σ_j (1 − u_j)²

- w_i = 1/σ_i², with σ_i² = p_i(1 − p_i)/K + σ_match². This is the effective-variance weighting used in CMB.
- λ ≈ 0.1–0.5 encodes the prior that a fact was absorbed unless the evidence says otherwise. It is needed because the system is underdetermined with four items or fewer.

Facts with u_j < 0.5 are displayed as "likely not registered" beside the gaps, so the sender repairs the cause and not only the missed action. A handoff fit factor mirrors the respirator ratio of outside to inside concentration:

FF = Σ c_i / (Σ c_i (1 − r_i) + ε), with ε = 0.5

Surfacing follows air-quality-index logic, where the dominant pollutant sets the index. Any unresolved item with c_i = 10 keeps the patient "open" regardless of FF, so averages cannot hide a single critical gap.

**Optional embodiments.**
- *Long cross-cover lists (more than 20 patients).* Sealing is restricted to patients with c_i = 10 items. For the rest, a weaker passive exposure bound applies: an item is flagged if its on-screen time was shorter than its word count divided by a typical silent reading rate of about 4 words/s (estimate).
- *Fully passive variant.* Understanding is inferred from gaze or backchannels with no spoken plan. This is disclosed as an option, with the stated risk that single-trial validity is unproven.

## Physics & Logical Feasibility
No new physics or components are required. The system combines LLM sampling, NLI classification, streaming speech recognition and bounded least squares. Its limits are statistical and logical:
- Derivability estimates carry binomial error, which is why the class thresholds sit well away from 0 and 1.
- The additive uptake model is a first-order approximation. Its output is a ranked hint, not a diagnosis.
- Failing to regenerate an item does not prove ignorance. It establishes a discordance, and the cost of a false alarm is a few seconds of reveal.
- Passing does not prove complete understanding. Like a fit test, it samples a few challenge conditions.

Critical prerequisites are a sender-approved note available before handoff, an overlap period in which both clinicians are present, and speech capture adequate for ward noise. Recognition and matching latency of a few seconds is an estimate from current streaming systems, not a measured result.

## Implementation Readiness & Key Constraints
The roadmap has four stages:
1. **Retrospective calibration.** On de-identified handoff notes, compare proxy derivability with clinicians' actual regeneration rates and tune the class thresholds.
2. **Simulation-lab studies.** Measure matching accuracy, time per patient, and false-gap rate.
3. **Silent-mode ward pilot.** Compute scores without displaying them.
4. **Stepped rollout.** Deploy unit by unit with fail-open defaults.

Dependencies are FHIR read access, an existing ambient-capture pipeline, and an LLM hosted within the hospital's compliance boundary. The main engineering challenges are clinical NLI accuracy on terse speech, criticality assignment, and tuning seal counts to each unit's time budget. Estimated cost is $6–8M over roughly three years, covering engineering, clinical validation and integration. This is an estimate and sits under the $10M ceiling.

## Utility & Purpose
The system gives clinical teams an in-the-moment check that the receiver's working plan matches the sender's, localised to specific actions, contingencies and the facts behind them. It works by substitution: the receiver's spoken plan replaces the sender's recitation and the receiver's own list-writing, and the verbal exchange shrinks to the discordant items. Workload neutrality is a design constraint enforced by the time budget, not a demonstrated outcome. Beneficiaries are bedside nurses at shift change, resident and hospitalist sign-out, ED-to-ward and ICU-to-ward transfers, and patients, who bear the consequences of lost contingency plans.

## Potential Applications & Impact
Beyond hospitals, the same mechanism applies wherever an AI summary mediates a transfer of responsibility: control-room shift turnover in utilities and process plants, maintenance handover in aviation, incident-command transitions, and AI-agent-to-human takeover. The unexplained class has a use of its own, since it flags plan items whose rationale is absent from the record and so exposes tacit knowledge.

As enabling technology, the marker matrix gives team-cognition research a quantitative, per-fact measure of shared understanding. That measure can be compared across units, note formats and AI models. It also gives developers of clinical summarisation an outcome metric based on what receivers can regenerate, not on text overlap. Longer term, it shifts AI documentation from producing artefacts that look complete toward producing ones that can be verified.

## Market/Adoption Feasibility (If Applicable)
The system is software-only and runs on devices and ambient-capture infrastructure that hospitals are already deploying. Marginal cost per handoff is dominated by a few hundred short LLM generations per patient, which is modest at current inference prices (estimate). Adoption barriers are EHR integration effort, clinician acceptance of speaking a plan aloud, union and privacy concerns about recorded speech, and local governance of criticality rules. Enablers are existing I-PASS familiarity, since the step resembles receiver synthesis, accreditation attention to handoff communication, and open publication, which lets any EHR vendor or hospital informatics team implement it without licensing.

## Risk & Counterarguments
- **Proxy mismatch.** Proxy derivability may not track human derivability, causing poor seal choices.
- **Legitimate practice variation.** Different but acceptable plans will register as gaps, although surfacing a genuinely different plan is arguably correct.
- **Fatigue.** Generating a plan is harder than reading one for tired staff.
- **Delay.** Sealing delays information, which the 90-second fail-open and emergency bypass mitigate.
- **Recognition errors.** Speech-recognition and NLI errors could erode trust.
- **Surveillance.** Fit factors could be misused for performance management. Scores should be ephemeral and never attached to individuals.
- **Regulation.** Audio capture raises consent and recording-law issues, and regulatory status as clinical decision support needs a jurisdiction-specific determination.

## Open Questions & Future Research Directions
- How well does LLM-estimated derivability predict clinician regeneration, by specialty and experience?
- What seal count and criticality mix maximise detected gaps per second of speech?
- Does the linear uptake model hold, or are interaction terms between facts needed?
- Does blind generation improve retention? The generation effect (Slamecka & Graf, 1978) suggests so, but it is untested here.
- How should disagreement be handled when the receiver's NOVEL item is better than the sender's plan?
- Can passive signals reduce the spoken component for long cross-cover lists?
- What is the right validation endpoint: reconciled discrepancies, post-handoff queries, or adverse events?

## Novelty Threshold Justification
**Medium Novelty.** Blind regeneration relates to I-PASS receiver synthesis and to the generation effect. The closest items found by search are receiver-driven I-PASS ([PMC7382547](https://pmc.ncbi.nlm.nih.gov/articles/PMC7382547/)), ambient-AI checklist matching for handoffs ([PMC13326726](https://pmc.ncbi.nlm.nih.gov/articles/PMC13326726/)), and a receiver-synthesis gate proposed for agent-to-human takeover ([GitHub](https://github.com/Unjuno/agent-interface/issues/6112)). Three elements appear to be new relative to these:
- sealing selected by sampled derivability under an exposure-bounded proxy;
- an ablation-derived marker matrix linking plan items to precursor facts;
- a CMB-style bounded inversion that estimates per-fact uptake from which items were regenerated.

This rests on three searches and recall. No patent database was searched, so the conclusion is provisional.

## References & Prior Art Checks
From recall:
- Starmer AJ et al., "Changes in medical errors after implementation of a handoff program," NEJM 2014.
- Chang VY, Arora VM et al., "Interns overestimate the effectiveness of their hand-off communication," Pediatrics 2010.
- Hartman V et al., LLM-generated emergency medicine handoff notes, JAMA Network Open 2024.
- Watson JG et al., effective-variance weighting for the mass balance receptor model, Atmospheric Environment 1984.
- OSHA 29 CFR 1910.134 Appendix A (fit testing).
- Slamecka NJ, Graf P, "The generation effect," 1978.

**Prior art searched:**
1. Query: `handoff receiver states plan first before sender's plan revealed "receiver-driven" OR "blind" synthesis automated comparison sender receiver mental model I-PASS`. Results used:
   - [I-PASS adaptation across settings](https://pmc.ncbi.nlm.nih.gov/articles/PMC7382547/)
   - [Receiver-synthesis research issue](https://github.com/Unjuno/agent-interface/issues/6112)
   - [CORES added to I-PASS](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7056293/)
2. Query: `AI system detects gaps in shared understanding during clinical handoff comparing receiver teach-back to sender note LLM ambient speech patent OR paper`. Results used:
   - [Ambient AI for OR-to-ICU handoffs](https://pmc.ncbi.nlm.nih.gov/articles/PMC13326726/)
   - [Structured State Reconciliation](https://arxiv.org/pdf/2608.28907)
   - [Omission blindness in LLM judges](https://arxiv.org/pdf/2608.31016)
3. Query: `handoff note deliberately withholds OR masks plan items so receiving clinician regenerates them "generation effect" OR cloze verification of understanding LLM handoff`. No direct match. Adjacent result used:
   - [Structured survey including SBAR completeness checking](https://arxiv.org/pdf/2608.05993)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/sealed-plan-handoff-fit-test-with-receptor-model-inversion-of-receiver-understanding)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-sealed-plan-handoff-fit-test-with-receptor-model-inversion-of-receiver-understanding)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-sealed-plan-handoff-fit-test-with-receptor-model-inversion-of-receiver-understanding)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Sealed-Plan-Handoff-Fit-Test-with-Receptor-Model-Inversion-of-Receiver-Understanding.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Sealed-Plan-Handoff-Fit-Test-with-Receptor-Model-Inversion-of-Receiver.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Sealed-Plan-Handoff-Fit-Test-with-Receptor-Model-Inversion-of-Receiv.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/UXm1KJwbwAnHA0HPUXMJh5SRJ0MkFzX0mp_P2sD9wW8)
- [View Implementation Guide on Arweave](https://arweave.net/-G_r5ob3EJJ4xUX2RFjQBIhNoU0UHVJeusTyAhoGNyI)

**Suggested Citation:**
> Unpatentable.org (2026). *Sealed-Plan Handoff Fit Test with Receptor-Model Inversion of Receiver Understanding.* Defensive Publication Series.
> https://unpatentable.org/innovation/sealed-plan-handoff-fit-test-with-receptor-model-inversion-of-receiver-understanding

---

```json
{
  "domain": "Human-Centered Technologies",
  "subdomain": "Team Cognition",
  "published": "2026-12-07",
  "arweave_main_tx": "UXm1KJwbwAnHA0HPUXMJh5SRJ0MkFzX0mp_P2sD9wW8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "-G_r5ob3EJJ4xUX2RFjQBIhNoU0UHVJeusTyAhoGNyI",
  "value_unlocked": "$81B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
