---
title: 'Crude Oil Assay: What It Contains, How Each Property Is Measured, and How Refiners Use It'
seo_title: 'Crude Oil Assay: Properties, Test Methods, Uses | Rombo AI'
date: 2026-12-28T06:00:00.000Z
last_modified_at: 2026-12-28T06:00:00.000Z
permalink: /blog/crude-oil-assay-properties-methods
layout: article
author: 'Martina [Marketing Specialist, Rombo AI]'
image: /img/blog/crude-oil-assay-structure.jpg
image_alt: 'Diagram of how a crude oil assay is built and used, in four columns from left to right. One, whole crude, with a common ASTM method for each property: density and API gravity (D5002), sulfur (D4294, D2622), acid number (D664, D8045), water and sediment (D4007, D4006, D4928), salt (D3230), pour point (D5853), viscosity (D445, D7042), vapour pressure (D6377), nickel and vanadium (D5708, D5863), asphaltenes (D6560 or IP 143), carbon residue (D4530), nitrogen (D4629, D5762) and hydrogen sulfide where relevant. Two, distillation: true boiling point distillation to ASTM D2892, with 14 to 18 theoretical plates and a 5:1 reflux ratio up to 400 degrees Celsius atmospheric equivalent temperature, giving physical cuts and yields by mass and volume; a vacuum potstill to ASTM D5236 for the heavy part, up to about 565 degrees; and simulated distillation to ASTM D7169, a fast boiling curve up to 720 degrees from a small sample with no physical cuts. Three, cuts and their properties, with example cut points: light naphtha up to 80 degrees (octane, composition, vapour pressure), heavy naphtha 80 to 175 (composition, mercaptans), kerosene 175 to 230 (smoke point, freezing point, acidity), gas oil 230 to 375 (cetane index, cloud point, cold flow), vacuum gas oil 375 to 565 (nickel, vanadium, nitrogen, carbon residue) and vacuum residue above 565 (nickel, vanadium, carbon residue, asphaltenes, viscosity); every cut also gets yield, density and sulfur. Four, uses: valuation and selection, planning models for crude choice, unit throughput and product blending, crude unit feed blending, and unit limits on sulfur, metals, carbon residue, acid number and salt. A band below shows the check between full assays: an incoming cargo from a mixed tank sampled at three levels gets a short inspection set of density, sulfur, acid number and simulated distillation, which is compared with the reference assay by the same methods against agreed trigger bands; the outcome is to accept, adjust the blend, re-run the planning model or request a new assay.'
image_width: 1600
image_height: 900
image_caption: 'How a crude oil assay is built and used: whole-crude properties, distillation into cuts, the properties of each cut, and the decisions they feed. Methods from ASTM scope pages; cut points are examples and vary by assay. Simplified. Original diagram by Rombo AI.'
excerpt: 'What a crude oil assay contains, the standard method behind each property, how refiners use assay data for valuation, planning and blending, why the assay on file drifts away from the cargo, and how to check each cargo against it.'
description: 'What a crude oil assay contains, the ASTM method behind each property, how refiners use assay data, and how to check each cargo against the assay on file.'
markdown_content: |-
  ## TL;DR

  - **A crude assay has three layers:** whole-crude properties, a true boiling point (TBP) distillation into cuts, and the properties of each cut. A full assay needs many litres of crude and can take weeks; shorter versions cover the whole crude only.
  - **Every number belongs to a method.** API gravity, sulfur, acid number, salt, metals and yields each have their own ASTM method, and the method decides what the number can support.
  - **Refiners use assays to value and select crudes,** feed planning models, set blends and stay within unit limits on sulfur, metals, acidity and salt.
  - **An assay is a snapshot.** Grades change, pipelines blend streams and samples miss layers in a tank, so the assay on file drifts away from the cargo in the tank.
  - **The practical answer is a short inspection set on each cargo,** compared with the reference assay against agreed triggers for a re-run, a planning update or a new assay. Fast screening, NMR-based methods included, fits that comparison step, not the assay itself.

  Buyers ask for it before a purchase, planners load it into their models, and the laboratory is asked to confirm it when the cargo arrives. The crude assay is the reference description of a crude oil, yet the word covers documents of very different depth, built from dozens of standard methods and often several years old by the time they are used.

  Our [crude oil analysis glossary](/blog/crude-oil-analysis-glossary) defines the assay in one entry, and our [comparison of laboratory testing, NIR and high-field NMR](/blog/ai-crude-oil-analysis-lab-vs-nir-vs-high-field-nmr) treats it as one option among several. This guide is about the assay itself: what it contains, which method produces each number, how refiners use the data and how to tell when the assay no longer describes the cargo.

  ## What a crude oil assay contains

  A crude assay is built in three layers.

  **Whole-crude properties.** Density or API gravity, sulfur, acid number, water and sediment, salt, pour point, viscosity, vapour pressure, metals, asphaltenes, carbon residue, nitrogen and, where relevant, hydrogen sulfide. They describe how the crude handles, what it will corrode or poison, and how it compares with other grades.

  **Distillation into cuts.** [ASTM D2892](https://store.astm.org/d2892-25.html) distils stabilised crude in a column of 14 to 18 theoretical plates at a 5:1 reflux ratio, up to 400 °C atmospheric equivalent temperature (AET), and reports yields by mass and by volume. The heavier part continues in a vacuum potstill to [ASTM D5236](https://store.astm.org/d5236-25.html), up to about 565 °C AET for most samples. The D5236 scope warns that the two methods' curves and fraction qualities are not comparable, so a merged curve should state where one method hands over to the other. Simulated distillation by gas chromatography, [ASTM D7169](https://store.astm.org/d7169-23.html), gives a boiling point distribution up to 720 °C from a small sample, with a correlation to D2892 in an appendix, but it produces no physical cuts to test.

  **Properties of each cut.** Each cut gets the tests that matter downstream. A published sheet such as TotalEnergies' [CLOV assay](https://trading.totalenergies.com/wp-content/uploads/2025/11/CLOV.pdf) is typical: octane numbers and composition for naphtha, smoke point and freezing point for kerosene, cetane index and cold flow for gas oil, and metals, nitrogen, Conradson carbon and asphaltenes for vacuum distillate and residue, with density and sulfur for every cut.

  Cut width matters. A [2014 AIChE conference paper on interpreting assays](https://aiche.org/conferences/southwest-process-technology-conference/2014/proceeding/paper/interpretation-crude-assay-information) notes that many properties blend non-linearly, so a cut that is too wide can mispredict the products made from it.

  ### Full assay, short assay, spot check

  The names vary: laboratories offer [full and mini assays](https://www.intertek.com/petroleum/crude-oil-assay/), and one refiner's research group distinguishes flash, full and third-party assays ([Chevron, 2023](https://cdn.osisoft.com/osi/presentations/2023-AVEVA-San-Francisco/UC23NA-2AAU05-Chevron-Alfonso-Chevron-Crude-oil-assay-program-overview.pdf)). Three levels are useful in practice:

  - **Full (comprehensive) assay:** whole crude, TBP and vacuum distillation, and a panel on every cut. One independent laboratory's [technical note](https://www.amspecgroup.com/wp-content/uploads/2012/06/9-techtalk.pdf) asks for at least 2 × 5 gallons of crude and quotes one to four weeks, depending on the cuts and tests in the template. [INA's central laboratory](https://www.ina.hr/en/customers/products-and-services/services/central-testing-laboratory/crude-oil-assay/) uses up to 14 litres for the TBP run and up to 4 litres for the potstill.
  - **Short (inspection or mini) assay:** whole-crude properties, often with simulated distillation instead of physical cuts. Enough to recognise a grade and check its main specifications.
  - **Spot check:** a few properties on an incoming cargo or tank, such as density, sulfur, water and salt, compared with the assay on file.

  ## Property, method and decision: the assay in one table

  The table lists the methods most often behind the numbers on a crude assay. Scopes are taken from the ASTM and Energy Institute pages; where a method does not name crude oil in its scope, the table says so.

  | Property | Standard method(s) | What it supports |
  | --- | --- | --- |
  | Density, API gravity | D5002 for crude (digital density analyzer, 15–35 °C); D4052 for cuts, which refers crude to D5002 | Price differentials, volume-to-mass conversion, a first check that the cargo is the grade |
  | Sulfur | D4294 (EDXRF; crude listed, 17 mg/kg to 4.6% m/m); D2622 (WDXRF; crude listed, from 3 mg/kg); D5453 (UV fluorescence, 1–8,000 mg/kg, liquids boiling about 25–400 °C, so light cuts) | Sweet or sour pricing, hydrotreating load, sulfur recovery capacity, product specifications |
  | Acid number (TAN) | D664 (potentiometric); D8045 (thermometric, written for crude, 0.1–16 mg KOH/g); D664 refers crude to D8045 | Corrosion review of hot sections, blend limits |
  | Water and sediment | D4007 (centrifuge); D4006 (distillation); D4928 (coulometric Karl Fischer) | Paid volume, desalter load |
  | Salt | D3230 (electrometric, 3.5–500 mg/kg or 1–150 PTB) | Whether to desalt, desalter performance, overhead corrosion |
  | Pour point | D5853 for crude (upper and lower pour point, down to −36 °C); D97 for products, which refers crude to D5853 | Storage heating, pipeline and cold-weather handling |
  | Viscosity | D445 (glass capillary, transparent and opaque liquids); D7042 (Stabinger; crude oils named) | Pumping, pipeline and heat exchanger design |
  | Vapour pressure | D6377 (VPCR<sub>x</sub> at 37.8 °C, vapour-to-liquid ratio 4:1 to 0.02:1) | Safe storage and transport, vapour losses |
  | Distillation, yields | D2892 (TBP to 400 °C AET); D5236 (vacuum potstill to about 565 °C AET); D7169 (simulated distillation to 720 °C, no cuts) | Valuation, planning models, cut points, unit loading |
  | Nickel, vanadium | D5708 (ICP-AES, crude and residual fuels); D5863 (flame AAS) | Catalyst poisoning in conversion units, residue disposition |
  | Asphaltenes | D6560 / IP 143 (heptane insolubles, crude topped to 260 °C) | Fouling, [blend compatibility](/blog/crude-oil-compatibility-asphaltene-stability), residue upgrading |
  | Carbon residue | D4530 (micro method, equivalent to Conradson D189) | Coke-forming tendency of coker and cracker feeds |
  | Nitrogen | D4629 (0.3–100 mg/kg, cuts boiling about 50–400 °C); D5762 (40–10,000 mg/kg); neither names crude oil | Catalyst inhibition in hydrotreating and cracking |
  | Hydrogen sulfide | D7621 (fuel oils; Appendix X1 gives a procedure for crude, without full precision) | Safety at receipt and in storage |

  Sources: ASTM scope pages for [D5002](https://store.astm.org/d5002-22.html), [D4052](https://store.astm.org/d4052-22.html), [D4294](https://store.astm.org/d4294-24.html), [D2622](https://store.astm.org/d2622-26.html), [D5453](https://store.astm.org/d5453-25.html), [D664](https://store.astm.org/d0664-24.html), [D8045](https://store.astm.org/d8045-17r23.html), [D4007](https://store.astm.org/d4007-22.html), [D4006](https://store.astm.org/d4006-22.html), [D4928](https://store.astm.org/d4928-26.html), [D3230](https://store.astm.org/d3230-26.html), [D5853](https://store.astm.org/d5853-24.html), [D97](https://store.astm.org/standards/d97), [D445](https://store.astm.org/d0445-26.html), [D7042](https://store.astm.org/d7042-25e01.html), [D6377](https://store.astm.org/d6377-20.html), [D5708](https://store.astm.org/d5708-15r20e01.html), [D5863](https://store.astm.org/d5863-22.html), [D6560](https://store.astm.org/d6560-22.html), [D4530](https://store.astm.org/d4530-25.html), [D4629](https://store.astm.org/d4629-24.html), [D5762](https://store.astm.org/d5762-24.html), [D7621](https://store.astm.org/d7621-16r21.html); Energy Institute page for [IP 143](https://www.energyinst.org/industry/publications/topics/ip-test-methods/ip-143-determination-of-asphaltenes-heptane-insolubles-in-crude-petroleum-and-petroleum-products).

  Three points sit behind the table:

  - **Some numbers are defined by the method.** Pour point, asphaltenes, acid number and water all change with the method; our [note on TAN in crude oil](/blog/tan-crude-oil-astm-d664-d974) shows how D664 and D8045 differ.
  - **Water by centrifuge reads low.** The D4007 scope states that the water it detects is almost always lower than the actual content, and names D4006 as the preferred and most accurate method for water.
  - **Methods change.** D4377, a Karl Fischer method for water in crude that older assays may cite, was [withdrawn in 2020 without replacement](https://store.astm.org/d4377-00r11.html). Compare a cargo with an assay method by method.

  ## How refiners use assay data

  **Valuation and selection.** A crude is worth the value of the products it can make, minus its cost; the assay's yields and cut properties are the inputs. The basis matters: engineers at Hindustan Petroleum [showed with two hypothetical crudes](https://digitalrefining.com/article/1000480/crude-oil-selection-optimisation-by-weight-or-by-volume) that a weight-based and a volume-based calculation can value the same pair differently, by several dollars per barrel, because crude is traded by the barrel while products are sold in their own units.

  **Planning models.** Assay data are loaded into the linear programming (LP) and scheduling models that choose crudes, set unit throughputs and plan product blending, usually after re-cutting the assay to the refinery's own cut points. Errors in the TBP curve or the cut properties carry straight into the plan. Our guide to [crude oil analysis across the refinery](/blog/crude-oil-analysis-refinery-process-economics) shows where these decisions sit and how to value the information behind them.

  **Blending and unit limits.** Many constraints are written as crude or cut properties: sulfur against hydrotreating and sulfur recovery capacity, metals and carbon residue against catalyst life in conversion units, acid number against the metallurgy of hot sections, salt against desalter performance. The assay tells the planner which crude reaches which limit first.

  **Public assay libraries.** Several producers and traders publish assays for the grades they sell, each with a disclaimer that limits how far the data can be relied on:

  - [ExxonMobil](https://corporate.exxonmobil.com/what-we-do/energy-supply/crude-trading/crude-oil-assays) lists 43 grades with PDF and spreadsheet downloads.
  - [bp](https://www.bp.com/en/global/bp-trading-and-shipping/documents-and-downloads/technical-downloads/crudes-assays.html) lists more than 30 grades with API gravity, sulfur, acidity and sample date. Murban, for example, appears at 40.0 °API and 0.77 wt% sulfur, from a sample taken in July 2022.
  - [Equinor](https://www.equinor.com/energy/crude-oil-assays) publishes spreadsheet assays with issue dates, including greenhouse gas intensities for the field blends it operates.
  - [TotalEnergies](https://trading.totalenergies.com/en/business-customers/oil/crude-assays/) lists 58 grades with an assay date for each.

  These libraries are a sound starting point for screening a grade, and their dates show their limit: on bp's list the sample dates run from 2012 to 2026, and on TotalEnergies' list the assay dates run from 1997 to 2021.

  ## Why the assay drifts away from the cargo

  An assay describes the sample that was distilled. Four things separate it from the next cargo:

  1. **The grade changes.** Fields decline, new wells come on stream and operators change how streams are combined. The AIChE paper notes that tight oil can differ markedly between adjacent wells and that quality can change quickly over time.
  2. **Streams are blended upstream.** Pipeline and export grades are mixtures. At an October 2024 meeting of the Crude Oil Quality Association, [as reported by Argus](https://argusmedia.com/en/news-and-insights/latest-market-news/2619375-industry-group-eyes-us-crude-export-standards), one speaker noted that US Gulf Coast export terminals each set their own specifications while all selling WTI, and overseas refiners have complained about metals and acid content. Chevron's 2023 presentation shows a crude with the same name and similar API gravity delivering more vacuum residue and less diesel than its recommended assay.
  3. **The sample was not the cargo.** A full assay starts from one sample. If it came from one level of a stratified tank or a poorly mixed receiver, every number inherits the error. Our guides to [crude oil sampling](/blog/crude-oil-sampling) and [tank stratification](/blog/crude-oil-tank-stratification) explain how this happens.
  4. **Methods and laboratories change.** A revised method or a different laboratory can move a number without any change in the oil.

  There is no standard interval for renewing an assay. Chevron's presentation lists triggers rather than a fixed schedule: an assay flagged as invalid by validation checks, a newer third-party assay, commercial intelligence on production changes, or the need for current data and improved methods. It reported 266 assay updates across 2021 and 2022.

  The practical response follows: check each incoming cargo against the reference assay with a short inspection set, and agree in advance which differences lead to which action.

  ## Full assay, inspection assay or fast screening?

  | | Full assay | Inspection (short) assay | Fast screening |
  | --- | --- | --- | --- |
  | Content | Whole crude, TBP and vacuum distillation, cut properties | Whole-crude properties, often simulated distillation | Several whole-crude properties, measured or estimated by a calibrated model |
  | Turnaround | One to four weeks at one independent laboratory | Minutes to hours per test | Minutes per sample once calibrated |
  | Right tool when | A new grade, a confirmed quality shift, an out-of-date planning basis, a term contract | A cargo of a known grade checked against its assay; the main specifications are disputed | Many cargoes, tanks or tank levels to compare with the assay; choosing which samples go to the laboratory |
  | Not enough when | It no longer matches recent cargoes | Yields or cut properties are in question | A contract, certificate or dispute value is needed, or a sample falls outside the validated range |
  | What it decides | The reference for valuation and planning | Accept, adjust the plan or escalate | Which samples go to inspection or to a new assay |

  ## Illustrative example: one cargo against the reference assay

  *All values are hypothetical.* A refinery buys Grade M, a medium sour crude, against a reference assay made two years ago. This month's plan runs a crude unit blend of 70% Grade M and 30% Crude S by mass; Crude S is a light sweet grade at 40.0 °API and 0.40 wt% sulfur. The planning limit for sulfur in the crude unit feed is 1.50 wt%, set by sulfur recovery capacity, and the screening limit for acid number is 0.5 mg KOH/g by D664.

  The laboratory and the planners agreed trigger bands for Grade M beforehand, from method reproducibility and the spread of past cargoes: ±1.0 °API, ±0.15 wt% sulfur, ±0.15 mg KOH/g acid number and ±2.0 wt% for the residue above 565 °C. The receiving tank is mixed and sampled at three levels, which agree within repeatability, so stratification is unlikely. The composite gives:

  | Property | Method | Reference assay | Incoming cargo | Difference | Trigger band |
  | --- | --- | --- | --- | --- | --- |
  | API gravity | D5002 | 31.0 °API | 29.6 °API | −1.4 °API | ±1.0 |
  | Sulfur | D4294 | 1.90 wt% | 2.15 wt% | +0.25 wt% | ±0.15 |
  | Acid number | D664 | 0.25 mg KOH/g | 0.45 mg KOH/g | +0.20 mg KOH/g | ±0.15 |
  | Residue above 565 °C | D7169 | 22.0 wt% | 25.5 wt% | +3.5 wt% | ±2.0 |

  The residue reference is the D7169 curve run on the assay sample, so the comparison stays method by method.

  **All four differences exceed their bands and point the same way:** heavier, more sulfur, more acid. A consistent shift is more convincing than a single outlier, but the first step is still to repeat density and sulfur on the retained composite.

  **Sulfur matters most for this month's plan.** Sulfur blends by mass, so the planned blend gives 0.70 × 2.15 + 0.30 × 0.40 = 1.63 wt%, above the 1.50 wt% limit; with the assay values it was 1.45 wt%. The highest share of Grade M that meets the limit is x = (1.50 − 0.40) / (2.15 − 0.40) = 0.629, or about 63% by mass. To give the planners a volume, convert with specific gravity, SG = 141.5 / (°API + 131.5): 0.878 for the cargo and 0.825 for Crude S. Then 0.629 / 0.878 = 0.716 and 0.371 / 0.825 = 0.450, so Grade M is about 61% of the blend by volume.

  **The acid number still passes, but not everywhere.** The blend estimate is 0.70 × 0.45 + 0.30 × 0.10 = 0.35 mg KOH/g, below the screening limit, assuming 0.10 mg KOH/g for Crude S. A heavier, more acidic cargo can carry more of its acids into the vacuum gas oil and residue, so if the hot sections run close to their limits, ask for the acid number of those cuts.

  **Yields have moved.** Lower API gravity and 3.5 wt% more residue mean the planning model is valuing Grade M with a lighter barrel than the one in the tank. Re-run the LP with the assay adjusted to the cargo's whole-crude values and boiling curve, and add metals (D5708) and carbon residue (D4530) to this cargo, since a heavier bottom of the barrel often carries more of both.

  **Ask for a new assay if the shift repeats.** One cargo justifies an adjusted plan; two cargoes in the same direction, or a confirmed yield shift, justify a new full assay, or at least a new vacuum residue panel.

  ## Where NMR-based screening fits

  The comparison step in the example needs several properties from many samples, quickly: three tank levels, each cargo, sometimes each compartment. Several technologies compete for that step. NIR and infrared methods are mature and fast once calibrated: Chevron's research group described evaluating an infrared analyzer that combines a spectrum from about 20 mL of crude, taken in 8 to 15 minutes, with a density measurement and a basis assay to adjust the assay when a cargo arrives. Our [NIR vs NMR comparison](/blog/nir-vs-nmr-crude-oil-analysis) and our guide to [laboratory, at-line and online analyzers](/blog/crude-oil-analyzers-compared) cover the trade-offs.

  Rombo AI Platform is designed to estimate several crude properties, such as API gravity, sulfur, acid number and distillation yields, from one benchtop NMR scan; for supported workflows the company positions the measurement at about 15 minutes. In the assay workflow its role is screening: comparing incoming cargoes and tank levels with the reference assay, and spotting drift between full assays, so that the samples that need the reference methods or a new assay are found sooner. It does not replace the full assay, the TBP distillation or the reference methods, and salt, water, metals and vapour pressure stay with their ASTM methods. The prediction error for each property has to be demonstrated against the laboratory's own ASTM methods, with acceptance metrics agreed before a pilot, as our guide to [validating a property model against ASTM methods](/blog/validating-spectroscopic-property-model-astm-reference-methods) describes.

  The [crude oil monitoring use case](/use-cases/crude-oil-monitoring/) shows how the workflow is set up. To check which properties and cargo checks are realistic for your crude slate, start with a [feasibility review](/nmr-feasibility/). To receive new guides like this one, [subscribe to the Rombo AI newsletter](#newsletter-heading-article) at the bottom of this page.

  ## FAQ

  ### How long does a full crude oil assay take?
  It depends on the number of cuts and the tests on each. One independent laboratory quotes one to four weeks and asks for at least 2 × 5 gallons of crude. A short assay of whole-crude properties is much faster, because it skips the physical distillation and the cut panels.

  ### Can simulated distillation replace TBP distillation in an assay?
  For the boiling curve it is a fast check: ASTM D7169 covers crude oils up to 720 °C and includes a correlation with D2892. It produces no physical cuts, so it cannot give cut properties such as metals in the residue or the cold flow of the gas oil.

  ### How often should a crude assay be updated?
  There is no standard interval. Update it when cargo checks show a consistent shift beyond the agreed trigger bands, when the producer reports production changes or publishes a newer assay, or when the methods behind the old assay have changed.
---
