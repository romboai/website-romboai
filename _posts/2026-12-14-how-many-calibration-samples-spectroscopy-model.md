---
title: 'How Many Calibration Samples Does a Spectroscopic Property Model Need?'
seo_title: 'How Many Calibration Samples Does a Model Need? | Rombo AI'
date: 2026-12-14T05:00:00.000Z
last_modified_at: 2026-12-14T05:00:00.000Z
permalink: /blog/how-many-calibration-samples-spectroscopy-model
layout: article
author: 'Martina [Marketing Specialist, Rombo AI]'
image: /img/blog/how-many-calibration-samples-spectroscopy-model.jpg
image_alt: 'Diagram in three parts. Left, five drivers of the calibration count: property range and distribution, matrix variability such as crude families or oil types, model complexity with the ASTM E1655 rule of thumb of at least 6(k+1) samples and 24 after outliers for a PLS model with k factors, reference method precision against the target error, and outliers. Right, a schematic learning curve of error on independent samples against the number of calibration samples: a solid curve for a model built from scratch falls steeply and flattens above a dashed floor set by the reference method error, a vertical line marks the 6(k+1) floor, and a dashed curve for a pre-trained model flattens with fewer samples, labelled as measured on your own samples. Below, a calibration set that builds the model leads to an independent validation set that judges it, with at least 20 samples or 4(k+1) above five factors, covering the range and every sub-range, the same for any model.'
image_width: 1600
image_height: 900
image_caption: 'What sets the number of calibration samples, a schematic learning curve and the separate validation set. Rules of thumb from ASTM E1655 as summarised in a Metrohm white paper; k is the number of PLS factors. Schematic, not data. Original diagram by Rombo AI.'
excerpt: 'How many calibration samples a spectroscopic property model needs: the five factors that drive the number, the ASTM E1655 rule of thumb, how to choose the samples, why the validation set is sized separately, learning curves, an illustrative worked example and what changes with pre-trained models.'
markdown_content: |-
  ## TL;DR

  - **There is no universal number, but there is a method.** The count follows from the property range and distribution, the variety of oils, the model's complexity, the reference method's precision against the error you need, and the samples lost as outliers.
  - **ASTM E1655 gives a floor, not a target.** As summarised by an instrument maker, a PLS model with k factors needs at least 6(k+1) calibration samples, and no fewer than 24 after outliers are removed. Covering the range and each crude family usually takes more.
  - **Which samples matters as much as how many.** Scan many, select a spread-out subset within each crude family (for example with Kennard–Stone) and spend reference tests only on those.
  - **The validation set has its own count.** Independent samples covering the calibration range and every sub-range you claim. Cross-validation does not replace it.
  - **A learning curve tells you when to stop.** Once the error stops falling, more samples of the same kind buy little.
  - **Pre-trained models change the calibration count, not the proof.** They can need fewer local calibration samples; the validation set, the reference method and the acceptance criteria stay the same.

  "How many samples do we need?" is usually the first question when a laboratory plans a property model on a NIR, mid-infrared or benchtop NMR spectrometer. Each calibration sample costs at least one reference test: a sulfur determination, a titration, a distillation. Too few and the model fails on oils it has not seen; too many and the project spends weeks of laboratory time on a gain nobody can measure.

  This guide turns "it depends" into a plan. For the validation statistics, see our guide to [validating a spectroscopic property model against ASTM reference methods](/blog/validating-spectroscopic-property-model-astm-reference-methods). For moving a model to a second instrument, see [calibration transfer](/blog/calibration-transfer-spectroscopy-models-break-instruments-change).

  ## Why there is no single number

  A calibration model learns how a property changes with the spectrum from samples measured both on the spectrometer and by the reference method. It can only learn the variation those samples contain: a model built on light sweet crudes knows nothing of heavy sour ones, and one built mostly near 1 wt% sulfur knows little about 3 wt%.

  The [ICH Q2(R2) guideline](https://www.ema.europa.eu/en/documents/scientific-guideline/ich-q2r2-guideline-validation-analytical-procedures-step-5-revision-1_en.pdf), written for pharmaceutical procedures but explicit about multivariate models, puts it in one line: accuracy depends on how the calibration samples are distributed across the range and on the error of the reference procedure.

  Published work shows the spread. The simple feasibility procedure in [ASTM E1655](https://store.astm.org/e1655.html) starts with roughly 30 to 50 samples over the full range of the property. Sassu and co-authors built PLS models for API gravity, sulfur, acid number and distillation yields on 60 MHz proton spectra of more than 170 crude oils ([Magnetic Resonance in Chemistry, 2020](https://doi.org/10.1002/mrc.5093)); our guides to [benchtop NMR for petroleum labs](/blog/benchtop-nmr-petroleum-labs) and [machine learning on low-field NMR of crude oil](/blog/ml-for-crude-oil/) discuss this kind of work. Both numbers suit their purpose; neither carries over to your crude slate by itself.

  ## What drives the number of calibration samples

  | Factor | Why it matters | Practical rule or check |
  | --- | --- | --- |
  | Property range and distribution | A model interpolates. Thinly covered ends of the range fail first, and extreme samples carry high leverage. | Cover the full range you will report, ends included, and spread samples evenly. E1655's feasibility procedure asks for a range at least three, preferably five, times the reference method's reproducibility standard deviation. |
  | Matrix variability | Crude families, blends, additives or oil types (mineral or ester insulating fluids) change the spectrum in ways unrelated to the property, and can change how the property relates to it. | List the families the model must handle and set a minimum count in each. |
  | Model complexity | Each extra latent variable is one more thing estimated from the same data; too many fit noise. | For PLS with k factors, at least 6(k+1) samples and at least 24 after outlier removal (E1655 rule of thumb). Choose k by cross-validation and justify it. |
  | Reference precision vs target error | Reference error enters every calibration value and every validation difference. | Compare the target error with the method's repeatability and reproducibility. If they are close, use duplicate reference results or accept a wider target. |
  | How directly the property shows in the spectrum | A property tied to a clear spectral feature needs less coverage than one inferred through correlation, such as sulfur in a proton spectrum. | Expect more samples and more families for inferred properties, and check them family by family. |
  | Outliers and sample quality | Samples removed as outliers reduce the count; aged or poorly mixed samples add error. | Count samples after outlier removal and plan a margin. Scan and test the same, well-mixed oil, close in time. |
  | Instruments and conditions | Temperature, operator, day-to-day drift and a second instrument are variation the model must learn to ignore. | Measure calibration samples over several days and, where relevant, on each instrument, or plan a transfer. |

  Two of these factors are often misread.

  ### Model complexity and the E1655 rule of thumb

  ASTM E1655, the practice for infrared multivariate quantitative analysis (edition E1655-17, reaffirmed in 2024), links the calibration count to the number of variables in the model. For multiple linear regression, the 2017 edition limits the number of wavelengths k to one sixth of the number of calibration spectra. For factor-based models such as PLS, Metrohm's [white paper on quantitative NIR analysis to E1655](https://www.metrohm.com/content/dam/metrohm/shared/documents/white-papers/WP-029EN.pdf), based on the 2012 edition, summarises the recommendation as at least 6(k+1) calibration samples for k factors, with at least 24 left after outlier detection. A model with 4 factors needs at least 30 samples; one with 8 needs at least 54.

  Three cautions apply. The rule protects against fitting noise; it says nothing about coverage. k is estimated from a feasibility model and checked at the end. And the rule is written for infrared and for factor-based models. For petroleum products, [ASTM D8321](https://store.astm.org/d8321-25.html) covers the development and validation of infrared and Raman models; neither scope names NMR. For a model without latent variables, the count has to come from the data, through a learning curve.

  ### Reference precision against the error you need

  Every calibration value carries the reference method's error. E1655 notes that agreement between a spectroscopic estimate and a single reference result cannot be better than the reference method's repeatability, and that averaging repeated reference results improves both the reference data and the model.

  This sets a ceiling on what more samples can buy. If the target error is well above the reference method's reproducibility, a moderate set is enough. If the target is close to it, adding samples reduces the model's error only slowly, and duplicate reference tests may help more than new samples. If the target is below the reference precision, no number of samples can demonstrate it. Our [crude oil analysis glossary](/blog/crude-oil-analysis-glossary) defines repeatability and reproducibility as ASTM precision statements use them.

  ## Choosing which samples, not only how many

  Scanning is cheap; the reference test is the expensive part. So scan many samples and send a selected subset to the reference method.

  1. **Build a candidate pool.** Retained samples, receipts over several months, blends from the tank farm. Scan all of them.
  2. **Stratify.** Group the pool by crude family or oil type, and by property band where earlier results give a rough value.
  3. **Select for spread.** Within each group, the Kennard–Stone algorithm (Kennard and Stone, *Technometrics*, 1969) picks samples one at a time, each as far as possible in spectral space from those already chosen. The selection reaches the edges of the spectral variation instead of piling up in the centre, where routine samples cluster.
  4. **Check the property spread.** Spread in the spectra does not guarantee spread in the property. Fill gaps at the ends of the range by hand.

  One caution: selecting for spread pulls in unusual samples. That is the point, but each one should be confirmed as genuine, not contaminated or mislabelled.

  ## Calibration set and validation set: two jobs, two counts

  The calibration set builds the model; cross-validation inside it helps choose the number of factors. The validation set judges the model, which it can do only if none of its samples was used to build or tune it. [ICH Q14](https://www.ema.europa.eu/en/documents/scientific-guideline/ich-q14-guideline-analytical-procedure-development-step-5-revision-1_en.pdf) states this directly for multivariate models: independent validation samples are not part of the calibration set.

  The two sets are sized differently:

  - **Count.** The same Metrohm summary of E1655 gives at least 20 validation samples for models with up to five factors, and 4(k+1) above that.
  - **Range.** Validation samples should span most of the calibration range; the summary gives 95% for each parameter. [ASTM D6122](https://store.astm.org/d6122-25.html) separates local validation, when the validation samples do not span the calibration range, from general validation, when there are enough samples over a comparable range.
  - **Sub-ranges and families.** Each sub-range or family you want to claim needs its own samples. Our [validation guide](/blog/validating-spectroscopic-property-model-astm-reference-methods) shows a sulfur model that passed on 40 samples and failed on the eight high-sulfur ones.
  - **Independence in time.** Samples collected after the calibration is fixed test what routine use will meet.

  ## Learning curves: when to stop adding samples

  A learning curve plots prediction error against the number of calibration samples. Build models on growing subsets (for example 20, 30, 40 and 50 samples, each drawn several times), predict samples kept out of model building, and plot the average error.

  The curve usually falls steeply, then flattens. In a visible and near-infrared study of soil properties, [Kuang and Mouazen](https://dspace.lib.cranfield.ac.uk/handle/1826/7775) found that on one farm the error fell almost linearly from 25 to 100 calibration samples, with the largest drop between 25 and 50. Other materials flatten elsewhere, so draw the curve on your own samples.

  Read it against two lines: the target error and the floor set by the reference method's own error. If the curve has flattened above the target, more samples of the same kind will not help; the model needs different samples or a different method. If it is still falling, add samples where prediction residuals are largest.

  ## A worked example: sulfur across a refinery crude slate

  *All figures in this example are illustrative assumptions, not measured results.*

  A refinery laboratory wants to predict total sulfur in crude oil from a spectrum, with an X-ray fluorescence method such as [ASTM D4294](https://store.astm.org/d4294-24.html) as the reference.

  **Assumptions.**

  - Slate range: 0.1 to 3.5 wt% sulfur.
  - Four families: light sweet, medium sour, heavy sour and high-acid naphthenic crudes, plus blends of the two feed tanks.
  - Reference reproducibility R = 0.10 wt% across the range, so a reproducibility standard deviation of about 0.036 wt% (R / 2.77). A real plan takes R from the precision statement of the method version in use, where it usually changes with concentration.
  - A feasibility model on 30 samples suggests about 8 PLS factors, plausible for a property inferred indirectly.

  **Step 1: feasibility.** The range of 3.4 wt% is far above five times the reproducibility standard deviation (0.18 wt%). For a narrow-range property, such as the density of one crude grade, this check can fail; the answer is then a wider range or a different method, not more samples.

  **Step 2: the floor.** With k = 8, the rule of thumb gives 6 × 9 = 54 calibration samples.

  **Step 3: coverage.** The lab wants at least 12 samples per family, spread over each family's sulfur range: 48, below the floor. The plan takes 54 plus 6 as a margin for outliers: 60 calibration samples.

  **Step 4: selection.** The lab scans 220 retained samples, and Kennard–Stone, run within each family, picks 60. Using earlier laboratory results, the analyst swaps in two samples near 3.5 wt%. Only these 60 go to the reference method, tested close in time to the scan.

  **Step 5: learning curve.** Models built on 20 to 60 of these samples show where the error flattens. If it is flat from about 45, the set is sufficient. If it is still falling at 60, the lab adds 15 to 20 samples where residuals are largest, most likely heavy sour crudes.

  **Step 6: validation.** The rule of thumb gives 4 × 9 = 36; eight per family gives 32. The lab plans 40 validation samples from receipts over the two months after the model is fixed, topped up from retained samples not used in calibration where a family is missing, covering 0.1 to 3.5 wt%.

  **Total.** About 100 to 120 reference results: 60 to 80 for calibration and 40 for validation. With a pre-trained model, the calibration share may shrink, by an amount the same learning curve measures. The 40 validation samples do not.

  ## What changes with pre-trained and transfer-learning models

  A classical PLS model learns everything from the local calibration set: which spectral features matter, how they relate to the property and which variation to ignore. A pre-trained model has already learned general spectral structure from a large, varied library, so local samples adapt it rather than teach it from scratch. When the pre-training covers the variation a lab sees, fewer local samples can reach the same error, and instrument differences can matter less.

  Near-infrared work shows the mechanism. Mishra and Passos ([Chemometrics and Intelligent Laboratory Systems, 2021](https://doi.org/10.1016/j.chemolab.2021.104283)) updated convolutional networks, trained on thousands of spectra, to a new harvest season and to a new product recipe; in both cases the updated network predicted better than a recalibrated PLS model. The limits matter too: two datasets, new seasons and recipes rather than new instruments, and the update still used several hundred spectra or more from the new scenario.

  What does not change:

  - **Validation.** The independent validation set, its coverage, the reference method and acceptance criteria agreed in advance apply to any model.
  - **Applicability.** A pre-trained model still needs a rule that flags spectra unlike anything it was calibrated and validated on.
  - **The count is measured, not assumed.** The 6(k+1) rule does not apply to a network without latent variables; a learning curve does.

  PLS remains a strong, well-understood method, and NIR with PLS is mature on many refinery streams, as our [NIR vs NMR comparison](/blog/nir-vs-nmr-crude-oil-analysis) notes. Pre-training matters most with many properties, instruments or sites, the situation our posts on [multi-instrument compatibility](/blog/NMR_instrument_compatibility) and [multi-site deployment](/blog/NMR_deployment_multisite_scalability) describe.

  ## Where Rombo AI fits

  Rombo AI Platform is designed to estimate multiple properties from one benchtop NMR scan of crude oil, fuels or transformer oil. Its [foundation model](/blog/rose_foundation_model_NMR_spectral_data), pre-trained on millions of spectra, is designed to need less calibration data per property and to transfer across instruments and sites. How well that holds for your samples is what a pilot measures: a learning curve on your own oils, and an independent validation set measured by your ASTM or IEC reference methods, with the acceptance metrics agreed before the pilot starts. The chemist decides which results are used and which go to the reference method.

  For a [crude oil laboratory](/use-cases/crude-oil-monitoring/) or a [transformer oil laboratory](/use-cases/transformer-oil-monitoring/), a [feasibility review](/nmr-feasibility/) starts from your properties, reference methods and required precision, and tells you what a pilot would need: paired samples with reference results, and the range they should cover. To receive new guides like this one, subscribe to the Rombo AI newsletter at the bottom of this page.

  ## FAQ

  ### What is the minimum number of calibration samples for a PLS model?
  As a rule of thumb from ASTM E1655, at least 6(k+1) for a model with k factors, and no fewer than 24 after outliers are removed. It is a floor against overfitting. Coverage of the range and of each sample family usually sets the real number.

  ### Can cross-validation replace a separate validation set?
  No. Cross-validation helps choose the model's complexity and estimates performance on samples like the calibration set. Validation needs independent samples measured by the reference method, as our [validation guide](/blog/validating-spectroscopic-property-model-astm-reference-methods) explains.

  ### What happens when a new crude grade arrives?
  The outlier check should flag its spectra if they fall outside the calibration space. Send those samples to the reference method, add samples of the grade to the calibration, and validate on others not used to build the model. Our [crude oil analyzers comparison](/blog/crude-oil-analyzers-compared) shows where at-line models sit next to laboratory and online analysis.

  ### Does a pre-trained model need fewer validation samples?
  No. Pre-training can reduce the calibration samples a property needs. The validation set tests the result, not the way the model was built, so its size and coverage stay the same.
---
