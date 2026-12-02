---
title: 'Impurity Testing vs Impurity Identification: What Each Answers'
seo_title: 'Impurity Testing vs Identification: What Each Answers | Rombo AI'
date: 2026-12-02T06:00:00.000Z
last_modified_at: 2026-12-02T06:00:00.000Z
permalink: /blog/impurity-testing-vs-impurity-identification
layout: article
author: 'Martina [Marketing Specialist, Rombo AI]'
image: /img/blog/impurity-testing-vs-identification-decision-flow.jpg
image_alt: 'Decision flow from impurity testing to impurity identification. A batch sample is tested with a validated method such as HPLC-UV. The result for each organic impurity is compared with the ICH Q3A(R2) thresholds for doses up to 2 g per day: above 0.05% it is reported, above 0.10% or 1.0 mg per day it should be identified with LC-HRMS, isolation, NMR and a reference standard, and above 0.15% or 1.0 mg per day it should be qualified. The identified structure feeds back into testing as a specified impurity with its own response factor and limit. Residual solvents, elemental impurities and mutagenic impurities follow ICH Q3C, Q3D and M7.'
image_width: 1600
image_height: 900
image_caption: 'Testing answers "how much, and is it within its limit?"; identification answers "what is it?". Thresholds shown are the ICH Q3A(R2) values for new drug substances at a maximum daily dose up to 2 g/day. Simplified. Original diagram by Rombo AI.'
excerpt: 'Impurity testing measures whether an impurity is present and within its limit; impurity identification establishes what it is. A decision table, the ICH Q3A(R2) and Q3B(R2) thresholds that move work from one to the other, and an illustrative worked example.'
markdown_content: |-
  ## TL;DR

  - **Impurity testing answers "is it there, how much, and is it within its limit?"** It produces a number checked against a specification, using validated methods such as HPLC-UV, headspace GC or ICP-MS.
  - **Impurity identification answers "what is it?"** It produces a structure with stated evidence, usually from LC-HRMS, isolation and NMR, confirmed against a reference standard where possible.
  - **Thresholds connect the two.** Under ICH Q3A(R2), an organic impurity in a new drug substance above the identification threshold (0.10% or 1.0 mg per day, whichever is lower, at doses up to 2 g per day) should be identified.
  - **Area percent is not mass percent.** An unknown peak's response factor can move it across a threshold, so review the testing result and the identification decision together.
  - **AI can help on the identification side** by ranking candidate structures from NMR spectra; testing, qualification and release stay with validated methods and the chemist.

  "Impurity testing" and "impurity identification" are often used as if they were the same request. They ask different questions, use different tools and end in different records. A related-substances test can pass every batch for years without anyone knowing the structure of a minor peak; an identification project can run for weeks without changing a batch result.

  This note separates the two, shows which ICH thresholds move work from one to the other, and gives a decision table to use when an unexpected peak appears. For the full identification workflow, see our guide to [impurity identification in pharmaceutical quality control](/blog/impurity-identification-pharmaceutical-quality-control).

  ## What impurity testing answers

  Impurity testing is quantitative and routine. It asks whether an impurity is present above the reporting level, how much there is, and whether the result meets the acceptance criterion, using a method validated for release and stability testing.

  The main families are:

  - **Related substances (organic impurities).** Usually reversed-phase HPLC with UV detection. Known impurities are quantified against a reference standard or with an established relative response factor; unknown peaks are reported against the main component.
  - **Residual solvents.** Usually headspace GC, with limits based on the permitted daily exposures in [ICH Q3C](https://www.ema.europa.eu/en/ich-q3c-r9-residual-solvents-scientific-guideline). The solvents used in the process are known, so the task is quantitation, not structure elucidation.
  - **Elemental impurities.** A risk assessment under [ICH Q3D(R2)](https://www.ema.europa.eu/en/ich-q3d-elemental-impurities), with ICP-MS or ICP-OES where measurement is needed.
  - **Mutagenic impurities.** Under [ICH M7(R2)](https://database.ich.org/sites/default/files/ICH_M7%28R2%29_Guideline_Step4_2023_0216_0.pdf), the acceptable intake based on the threshold of toxicological concern is 1.5 µg per person per day for lifetime exposure, so testing often needs sensitive targeted methods such as GC-MS or LC-MS/MS.

  The output of testing is a reported value, a comparison with a limit and, for a release test, a pass or a fail. A relative retention time is a label for a peak, not a structure.

  ## What impurity identification answers

  Identification asks what the impurity is: its molecular formula, its connectivity and, where it matters, its stereochemistry. It is investigative and triggered by an event, not a batch schedule: a peak above the identification threshold, a new or growing peak in a stability study, an out-of-trend result, or a structure that might carry a mutagenic alert.

  A typical sequence starts with LC-MS or LC-HRMS for accurate mass, isotope pattern and fragments while the impurity is still in the mixture. When mass data cannot separate isomers, the impurity is enriched or isolated for 1D and 2D NMR, and the proposed structure is compared with a synthesised or purchased reference standard. Our article on [NMR vs mass spectrometry](/blog/nmr-vs-mass-spectrometry-compound-identification) explains why the two techniques are complementary, and the [compound identification guide](/blog/what-is-compound-identification-analytical-chemistry) describes how to state the strength of an identification.

  The output is a structure with an evidence level (tentative, probable or confirmed) and, once a reference standard exists, a better test: the impurity can become a specified impurity with its own response factor and acceptance criterion. When identification is not feasible, ICH Q3A(R2) expects a summary of the laboratory studies that document the unsuccessful effort.

  ## The ICH thresholds that connect testing and identification

  ICH Q3A(R2) defines three thresholds for organic impurities in new drug substances produced by chemical synthesis. Each is a limit above which an impurity should be reported, identified or qualified ([ICH Q3A(R2), Attachment 1](https://database.ich.org/sites/default/files/Q3A%28R2%29%20Guideline.pdf)).

  | Maximum daily dose | Reporting threshold | Identification threshold | Qualification threshold |
  | --- | --- | --- | --- |
  | ≤ 2 g/day | 0.05% | 0.10% or 1.0 mg per day intake, whichever is lower | 0.15% or 1.0 mg per day intake, whichever is lower |
  | > 2 g/day | 0.03% | 0.05% | 0.05% |

  The guideline adds that lower thresholds can be appropriate for an unusually toxic impurity, and that higher reporting thresholds need scientific justification.

  Degradation products in new drug products follow ICH Q3B(R2), which uses different dose bands. Its identification threshold, for example, is 0.2% or 2 mg total daily intake, whichever is lower, for maximum daily doses above 10 mg and up to 2 g, and 1.0% or 5 µg for doses below 1 mg ([ICH Q3B(R2), Attachment 1](https://database.ich.org/sites/default/files/Q3B%28R2%29%20Guideline.pdf)). Residual solvents, elemental impurities and mutagenic impurities have their own limits under Q3C, Q3D and M7, so a single percentage should not be copied across categories or products.

  ## Decision table: which question are you asking?

  | Question | Type of work | Typical techniques | Output | What triggers it |
  | --- | --- | --- | --- | --- |
  | Is a known impurity within its limit? | Testing (quantitation) | Validated HPLC-UV with a reference standard or relative response factor | Result vs acceptance criterion | Every release and stability test |
  | Are there unknown peaks above the reporting threshold? | Testing (detection and reporting) | The same related-substances method; peak purity by diode array | Unknowns reported by relative retention time | Every batch; a new route, site or formulation |
  | Are residual solvents and elemental impurities within limits? | Testing | Headspace GC; ICP-MS or ICP-OES after a Q3D risk assessment | Result vs Q3C or Q3D-based limit | Solvents used in the process; elemental risk assessment |
  | Is a potentially mutagenic impurity controlled? | Testing, after hazard assessment | Targeted GC-MS or LC-MS/MS at trace level | Result vs M7 acceptable intake | Structural alert or known mutagen in the route |
  | What is this peak? | Identification | LC-HRMS, MS/MS, isolation, 1D and 2D NMR | Proposed structure with stated evidence | Peak above the identification threshold; new or growing peak; OOS or OOT investigation |
  | Is the proposed structure correct? | Confirmation | Comparison with an authentic reference standard under the same conditions | Confirmed identity and a standard for future testing | Before the impurity is specified in a test |
  | Is this level acceptable for patients? | Qualification | Safety literature, toxicology studies, M7 assessment | Qualified limit | Level above the qualification threshold |

  Read the table left to right when planning work, and right to left when something happens: the trigger tells you which question you are answering and which records the work must produce.

  ## Worked example (illustrative numbers)

  Assume a new drug substance with a maximum daily dose of 300 mg. All numbers are illustrative, not from a real product.

  1. **Thresholds.** 1.0 mg out of 300 mg is about 0.33%, so the percentage values are the lower ones: reporting threshold 0.05%, identification threshold 0.10%, qualification threshold 0.15%.
  2. **Testing result.** The validated HPLC-UV method shows an unknown peak at relative retention time 1.32 with an area of 0.12% relative to the main peak. It is above the reporting threshold, so it is reported, and above the identification threshold, so it should be identified.
  3. **Response factor.** The area result assumes the unknown responds like the drug substance at the detection wavelength. If identification later yields a reference standard and a relative response factor of 0.7, the corrected level is 0.12% ÷ 0.7 ≈ 0.17%, now above the qualification threshold as well.
  4. **Same peak, different dose.** At 1.5 g per day, 1.0 mg corresponds to about 0.067%, which becomes the identification threshold; at 3 g per day the threshold is 0.05%.

  The testing question (is 0.12% within the acceptance criterion?) and the identification question (what is the peak at 1.32?) run in parallel, and the answer to the second can change the answer to the first.

  ## Where Spectra fits

  Spectra is Rombo AI's agent for NMR compound identification, a separate product line from Rombo AI Platform. It works on the identification side of the table only: for an uploaded NMR spectrum it highlights discriminating patterns, proposes structures and returns a ranked shortlist with confidence scores. It does not quantify impurities, test against specifications, qualify impurities or release batches.

  Three tasks should be kept apart. [Spectral matching](/blog/spectral-matching-library-search-compound-identification) compares a spectrum with reference records and works only when the compound is represented. Candidate ranking, which is what Spectra returns, orders plausible structures for review. Full structure elucidation needs the whole chain of orthogonal evidence: accurate mass, 2D NMR, isolation where needed and an authentic reference standard. A ranked shortlist can shorten the path from an isolated fraction to a testable hypothesis; the chemist and the validated reference methods remain the decision makers.

  If NMR interpretation of an enriched or isolated impurity is your bottleneck, see the [NMR compound identification use case](/use-cases/nmr-compound-identification/) or [try Spectra on a representative spectrum](https://spectra.rombo.ai).

  ## FAQ

  ### Does every unknown peak need to be identified?
  No. Under ICH Q3A(R2), an unknown above the reporting threshold is reported, and identification is expected above the identification threshold. Below it, identification is generally not considered necessary, but the guideline asks for analytical procedures for unusually potent potential impurities, and ICH M7 applies separately to mutagenic ones.

  ### Can NMR be used for impurity testing as well as identification?
  In some cases. Quantitative NMR can measure a known impurity against an internal standard, without a standard of the impurity itself, if acquisition is quantitative; see our article on [qNMR purity, calibration and accuracy](/blog/quantitative-nmr-qnmr-purity-calibration-accuracy). For trace-level related substances, chromatographic methods are usually more sensitive.

  ### Is a reference standard needed for both?
  Testing a specified impurity against its limit normally relies on a reference standard or an established relative response factor. In identification, an authentic standard compared under the same conditions is what moves a proposed structure to a confirmed one.

  To receive new guides like this one, subscribe to the Rombo AI newsletter at the bottom of this page.
---
