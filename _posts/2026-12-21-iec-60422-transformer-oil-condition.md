---
title: 'IEC 60422: How to Read Transformer Oil Test Results and Decide What to Do'
seo_title: 'IEC 60422: Reading Transformer Oil Test Results | Rombo AI'
date: 2026-12-21T06:00:00.000Z
last_modified_at: 2026-12-21T06:00:00.000Z
permalink: /blog/iec-60422-transformer-oil-condition
layout: article
author: 'Martina [Marketing Specialist, Rombo AI]'
image: /img/blog/iec-60422-transformer-oil-condition.jpg
image_alt: 'Diagram of how IEC 60422:2024 turns an oil sample into a decision, in four steps. One, category: each unit is assigned a category by equipment type and voltage (Table 1), covering transformers and reactors, tap-changers, instrument and protection transformers, circuit breakers and switchgear, and bushings. Two, tests and frequency: Group 1 routine tests, Group 2 complementary tests and Group 3 special investigative tests (Table 2), with a recommended frequency for each category (Table 4). Three, a class for each result: good, fair or poor against the interpretation table for that equipment type (Tables 5 to 9). Four, action: good means continue at the normal frequency, fair means test sooner and check related properties, poor means confirm with a fresh sample and consider corrective action. Below, five action families: reconditioning by physical processing for water, particles and gases; reclamation by chemical and physical processing for acids and polar ageing products; oil replacement; additives, meaning inhibitor and metal passivator; and investigating the cause, including sampling, contamination, dissolved gases and furans. A side panel lists how to read the report as a trend: a baseline after filling, the same method, laboratory and sampling temperature, the rate of change and not only the class, whether the tests agree, and gases and paper alongside the oil. No limits are shown.'
image_width: 1600
image_height: 900
image_caption: 'How IEC 60422:2024 links equipment, tests, condition classes and actions. Structure from the table of contents, foreword and clause 3 of the 2024 edition; class meanings as summarised by laboratories and tool makers. Simplified, no limits shown. Original diagram by Rombo AI.'
excerpt: 'How IEC 60422:2024 is organised and used: equipment categories, routine, complementary and special tests, good, fair and poor classes, the actions that follow, what changed since 2013, and how to read an oil report as a set of trends.'
description: 'IEC 60422:2024 explained: equipment categories, routine and special tests, good, fair and poor classes, what to do next and what changed since 2013.'
markdown_content: |-
  ## TL;DR

  - **IEC 60422 is a decision framework, not a single limits table.** It links each unit to a category, a set of tests, a test frequency, a class for each result and a typical action.
  - **Tests come in three groups:** routine tests confirm the oil is fit for service, complementary tests add specific information, special investigative tests answer questions of suitability and compliance.
  - **Each result is classed good, fair or poor** against the table for that type of equipment. Good means continue as planned, fair means test sooner, poor means confirm and consider corrective action.
  - **The action depends on the cause.** Water, particles and gases call for reconditioning; acids and polar ageing products call for reclamation or an oil change; a falling inhibitor calls for a decision on additives.
  - **The 2024 edition changed the tables,** so a unit can change class on paper without any change in its oil. Read results as trends, and validate any model-based screening against the IEC methods behind the classes.

  Most transformer oil reports end in a column of words: good, fair, poor. Behind them sits IEC 60422, the guide to supervising and maintaining mineral insulating oil in service. Our [transformer oil testing guide](/blog/transformer-oil-testing-properties-methods-nmr) maps the routine tests and names IEC 60422:2024 as the framework. This article goes one level deeper: how the standard is organised, how a result becomes a class and then an action, what changed in 2024, and how to read a report as a set of trends.

  It does not reproduce the standard's limits: they depend on the category and the edition, and belong in the document your organisation has adopted.

  ## What IEC 60422 covers, and what it leaves to other standards

  The current edition is [IEC 60422:2024](https://webstore.iec.ch/en/publication/66421), edition 5.0, published on 18 July 2024 by IEC technical committee 10. It replaced the 2013 fourth edition, which the IEC webstore lists as [withdrawn on the same date](https://webstore.iec.ch/en/publication/2110).

  Its scope is mineral insulating oils and other hydrocarbon-based liquids in transformers and other electrical equipment, strategic spares included, where the oil was originally supplied to IEC 60296 and sampling is practicable. Besides tests and evaluation, it covers reconditioning, reclaiming and decontaminating oil that contains PCBs. Three boundaries matter:

  - **Dissolved gases and furans are out of scope.** Gases follow IEC 60567 and IEC 60599; furanic compounds follow IEC 61198.
  - **New oil as delivered belongs to IEC 60296.** IEC 60422 starts once the oil is in the equipment, with recommended limits after filling and before first energisation.
  - **Other liquids have their own guides,** such as IEC 62975 for natural esters.

  ## How the standard is organised: from equipment to action

  The [table of contents of the 2024 edition](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_iec60422%7Bed5.0%7Db.pdf), published as a preview by VDE Verlag, shows a chain that runs through the document:

  1. **Category (clause 5, Table 1):** each unit is assigned a category by equipment type and voltage.
  2. **Tests (clause 7, Table 2):** one subclause per test, from colour and appearance to PCBs, corrosive sulphur, metal passivator and air release.
  3. **Frequency (clause 9, Table 4):** a recommended testing frequency for each category.
  4. **Classification (clause 9, Tables 5 to 9):** separate interpretation tables for transformers and reactors, tap-changers, instrument and protection transformers, circuit breakers and switchgear, and bushings.
  5. **Action (clause 9, Table 10):** corrective action, with a summary of typical actions.
  6. **Treatment (clauses 12 to 14, Annex A):** oil replacement, metal passivators, reconditioning, reclaiming and PCB removal, with a normative annex of criteria for reclamation and treatments.

  Two more clauses shape every result: clause 6 on sampling and clause 8 on oil in new equipment, the starting point of each unit's trend.

  ## Equipment categories and test frequency

  As summarised by [Amperis](https://amperis.com/en/resources/tools/moisture-in-transformer-oil-calculator/), a maker of transformer diagnostic tools, the 2024 edition uses categories A to C for power transformers and reactors, D and E for instrument and protection transformers, F for on-load tap-changer diverters, G and H for circuit breakers and switchgear, and K and L for bushings. Category A covers the most critical power transformers and reactors: those above 170 kV and those where continuity of supply is vital. The [2024 foreword](https://cdn.standards.iteh.ai/samples/104009/ea40436205bf4856b5a4dcff6b86b10b/IEC-60422.pdf) states that the former category O has been incorporated within category A. Check Table 1 of your copy before assigning a unit.

  The frequency in Table 4 is a baseline, not a ceiling. Clause 4 leaves the decision to intervene to the asset owner, weighing the unit's age, general condition, operating environment and duty, not only the oil: an expensive intervention near the end of a unit's life may not pay, while doing nothing on a relatively new unit can accelerate its ageing. The same oil result can justify different responses on two units in the same category.

  ## Routine, complementary and special investigative tests

  Clause 3 of the 2024 edition defines three groups:

  - **Group 1, routine tests:** the minimum needed to monitor the oil and confirm it is fit for continued service.
  - **Group 2, complementary tests:** additional tests that give more specific information and help decide whether the oil can stay in service.
  - **Group 3, special investigative tests:** used mainly to check whether the oil suits the type of equipment and meets environmental and operational requirements.

  Laboratory service lists show the split. [SGS](https://www.sgs.com/en/services/transformer-oil-testing) lists appearance, colour, water, acidity, breakdown voltage, and dissipation factor with resistivity as routine; interfacial tension, sediment, sludge and particles as complementary; and corrosive sulphur, DBDS, oxidation stability, density, viscosity, flash point and pour point as special investigative. Its annex references match the 2013 edition, so confirm the grouping in the edition you apply.

  In practice the groups describe an escalation path. If breakdown voltage falls while water is stable, count particles (IEC 60970), as our [breakdown voltage note](/blog/transformer-oil-breakdown-voltage) explains. If acidity and dissipation factor rise, check interfacial tension, sediment and sludge, and in inhibited oil the inhibitor (IEC 60666). Special investigative tests answer specific questions: is the oil corrosive to copper (IEC 62535, IEC 62697-1), can it be mixed with another oil, does it contain PCBs?

  ## Good, fair, poor: what each class asks for

  For each test, the interpretation table for the equipment type sets bands that laboratories and tools report as good, fair and poor; [Seetalabs](https://seetalabs.com/tools/fluid-condition/) describes "Good, Fair and Poor bands per property". Summaries of the 2024 edition by Amperis and of the 2013 edition by [Corné Dames](https://transformer-technology.com/article-hub/condition-monitoring-of-transformers-using-oil-analysis-data-vital-parameters-and-critical-values/) of Independent Transformer Consultants give the bands the same meaning:

  - **Good:** sampling and testing at the normal frequency is enough.
  - **Fair:** deterioration is detectable. Test more often and check related properties.
  - **Poor:** deterioration is abnormal. Confirm the result and consider corrective action.

  **The class belongs to a test, not to the transformer.** One sample can show good breakdown voltage, fair acidity and poor interfacial tension. Health indices that roll these into one score are built on top, with their own weighting.

  **Some results depend on conditions at sampling.** Both summaries read water limits at the oil's operating temperature, and the 2024 edition has an informative annex on normalising water for comparison and trending. Our [note on water in transformer oil](/blog/water-content-transformer-oil-karl-fischer) explains why the same ppm can mean very different relative saturation.

  **A poor result is first a reason to check the sample.** [Snowy Hydro's oil maintenance standard](https://www.snowyhydro.com.au/wp-content/uploads/2023/12/SHL-ELE-520-Transformer-Oil-Supervision-and-Maintenance.pdf) states that a single result should not drive action and that a fresh sample confirms it first. A wet bottle can fail a good oil.

  ## From class to action

  Clause 3 defines the two treatment routes. **Reconditioning** removes gases, water, particles and other contaminants by physical processing only. **Reclamation** removes soluble and insoluble polar contaminants by chemical and physical processing. Oil replacement has its own clause, with separate guidance below and above 72.5 kV and for equipment contaminated with PCBs, and clause 13 covers adding metal passivators to oil in service.

  The decision table is our summary of how a result pattern leads to an action family. It is not the standard's Table 10 and carries no limits: compare each result with the table for your equipment type and category.

  | What the report shows | Likely cause | Action family | Check before acting |
  | --- | --- | --- | --- |
  | Routine results good and stable | Normal service | Continue at the recommended frequency | Same method, laboratory and sampling routine next time |
  | One result fair, the others stable | Early deterioration, or a sampling effect | Test sooner; add the complementary test that explains it | Sampling temperature and container; the unit's previous results |
  | Water up, breakdown voltage down | Moisture ingress, or a wet sample | Reconditioning (drying, degassing, filtration) once confirmed | Resample at a recorded temperature; relative saturation |
  | Breakdown voltage down, water stable | Particles or fibres | Reconditioning (filtration) | Particle count (IEC 60970); condition of the sampling point |
  | Acidity and dissipation factor up, interfacial tension down | Oxidation products accumulating | Reclamation or oil replacement, weighed against the unit's age and duty | Sediment and sludge; inhibitor content; trend of all three |
  | Inhibitor falling in inhibited oil | Antioxidant being consumed | Decide on re-inhibition before it is depleted | Acidity and interfacial tension trend; oil type and supplier data |
  | Corrosive sulphur or DBDS detected | Risk of copper sulphide formation | Mitigation under the corrosive sulphur guidance; options include adding a metal passivator (clause 13) | IEC 62535 and IEC 62697-1 results; passivator content over time |
  | Any result poor | Abnormal deterioration or contamination | Confirm, then corrective action | Fresh sample; dissolved gases and furans for the solid insulation |

  Two points follow. Annex A lists parameters for which limits should be agreed and parameters to measure for a baseline and trending: a natural basis for acceptance criteria with a reclamation contractor. And reclamation cleans the oil, not the paper: as our [note on transformer oil acidity](/blog/transformer-oil-acidity) explains, the small acids that age cellulose are held mostly in the paper, so keep trending after treatment.

  ## What changed from the 2013 edition

  The foreword of the 2024 edition lists seven significant technical changes. In summary:

  1. New interpretation tables by plant type, with suggested corrective actions and new test methods.
  2. Revised action limits for all oil tests.
  3. Category O incorporated within category A.
  4. Interpretation of online moisture added, with an informative guideline for relative saturation from continuous monitoring (Annex B).
  5. More guidance on oil treatment, including criteria for reclamation.
  6. Updated guidance on corrosive sulphur.
  7. Changes in associated standards incorporated.

  Three consequences follow. **Update templates and software:** a rule set built on the 2013 tables will class some results differently, so state the edition on every report. **Do not read a class change across editions as a change in the oil:** re-evaluate historical results on one basis before trending. **Keep online and laboratory moisture apart:** online relative saturation has its own guideline and is not interchangeable with a Karl Fischer result in mg/kg.

  ## Read the report as a set of trends

  IEC 60422 classes single results, but it points to trends itself: Annex A names parameters to measure "for baseline and trending", and Annex C covers normalising water for the same purpose. Five habits make a trend readable:

  1. **Start from a baseline:** the sample taken after filling new equipment, before first energisation, and a new one after reclamation or an oil change.
  2. **Keep method, laboratory and sampling routine constant,** and record the oil temperature. Breakdown voltage, acidity and water are each method-dependent, as our notes on [breakdown voltage](/blog/transformer-oil-breakdown-voltage), [acidity](/blog/transformer-oil-acidity) and [water](/blog/water-content-transformer-oil-karl-fischer) show.
  3. **Watch the rate of change, not only the class.** A result that stays good but moves twice as far as last year deserves a shorter interval. [Marius Grisaru](https://hrcak.srce.hr/file/304745) notes in Transformers Magazine that most oil parameters do not trend linearly, so straight-line extrapolation to a limit is unreliable.
  4. **Check that the tests agree.** Water and breakdown voltage usually move together; acidity, dissipation factor and interfacial tension describe oxidation from different angles. [Doble](https://www.doble.com/assessing-transformer-condition-part-3/) treats a large swing in acidity between tests as a concern, since it changes significantly only with gross contamination, ageing or over-processing.
  5. **Read the oil with the gases and the paper.** Dissolved gases and furans sit outside IEC 60422 but answer what the oil classes cannot: what is happening to the solid insulation.

  ### Illustrative example: four annual samples from one unit

  The pattern is hypothetical and shown as classes, not values, so it cannot be mistaken for the standard's limits. The unit is a 132 kV transformer with inhibited oil.

  | Test | Year 1 | Year 2 | Year 3 | Year 4 |
  | --- | --- | --- | --- | --- |
  | Water content | Good | Good | Good | Good |
  | Breakdown voltage | Good | Good | Good | Good |
  | Inhibitor content | Good | Fair | Fair, falling | Poor |
  | Interfacial tension | Good | Good, falling | Fair | Fair |
  | Acidity | Good | Good | Good, rising | Fair |
  | Dissipation factor | Good | Good | Good, rising | Fair |

  Read row by row, Year 4 shows one poor and three fair results. Read as a trend, it shows a sequence that began in Year 2: the inhibitor was being consumed, interfacial tension responded first, and acidity and dissipation factor followed. That matches the [EA Technology guide to oil tests](https://eatechnology.com/media/iiqdwibb/quick-guide-oil-test-information.pdf), which notes that degradation speeds up once the inhibitor is depleted and that interfacial tension moves early. The electrical tests stayed good, as expected: breakdown voltage tracks contamination, not oxidation.

  In Year 2, a shorter interval and a decision on re-inhibition would have been timely. In Year 4, the steps are to confirm the results, add sediment and sludge tests, weigh reclamation against replacement with the unit's age and duty in mind, and check carbon oxides and furans for the paper.

  ## Where an NMR-based property panel fits

  The IEC 60422 evaluation relies on the methods in its normative references, such as IEC 60814 for water, IEC 60156 for breakdown voltage and IEC 62021 for acidity. A result classed against the standard stays with those methods.

  Rombo AI Platform is designed to estimate several properties from one benchtop NMR scan and to flag samples that move away from their own history. That fits the trend-reading side of IEC 60422 rather than its classes: screening between scheduled samples, so that a unit whose oil is changing goes to the full panel sooner. Published evidence on NMR for transformer oil is still limited, so we treat each property as a hypothesis until it passes validation on paired samples against the IEC method, with acceptance metrics agreed in advance. Our guides to [validating a spectroscopic property model against ASTM methods](/blog/validating-spectroscopic-property-model-astm-reference-methods) and to [how many calibration samples a model needs](/blog/how-many-calibration-samples-spectroscopy-model) describe that process.

  The [transformer oil monitoring use case](/use-cases/transformer-oil-monitoring/) shows how such a workflow can be structured. To test it on your own oils and reference methods, start with a free [feasibility review](/nmr-feasibility/). To receive new guides like this one, subscribe to the Rombo AI newsletter at the bottom of this page.

  ## FAQ

  ### Does IEC 60422 give one set of limits for all transformers?
  No. Limits depend on the equipment type and category, and the 2024 edition has separate interpretation tables for transformers and reactors, tap-changers, instrument transformers, switchgear and bushings. Read the limits for your category from the edition your organisation applies.

  ### Is IEC 60422:2013 still valid?
  The IEC withdrew the 2013 edition when the 2024 edition was published on 18 July 2024. Some procedures and contracts may still cite it, so state the edition on each report and re-evaluate historical results on one basis before trending them.

  ### Does a poor result mean the oil must be replaced?
  Not necessarily. A poor result first needs a confirming sample. The action depends on the cause: water and particles call for reconditioning, oxidation products for reclamation or replacement, and the choice also weighs the age and duty of the unit.
---
