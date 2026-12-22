---
title: 'Transformer Oil Acidity: What IEC 62021 and ASTM D974 Tell You About Oil and Paper Ageing'
seo_title: 'Transformer Oil Acidity: IEC 62021 vs ASTM D974 | Rombo AI'
date: 2026-12-09T06:00:00.000Z
last_modified_at: 2026-12-09T06:00:00.000Z
permalink: /blog/transformer-oil-acidity
layout: article
author: 'Martina [Marketing Specialist, Rombo AI]'
image: /img/blog/transformer-oil-acidity-oil-paper.jpg
image_alt: 'Diagram of where acids go inside a transformer. In the insulating oil, oxidation by oxygen and heat, after the inhibitor is consumed, forms small acids such as formic, acetic and levulinic acid and larger acids of the stearic and naphthenic type. The small acids strongly favour the paper and pressboard, where they are about 100 times more concentrated than in the oil and make up only about 10 to 15 percent of oil acidity in aged units; with water they shorten cellulose chains by hydrolysis, and ageing paper forms more water and acids. The larger acids stay mostly in the oil, part of continuing oxidation that can end in sludge. Water moves both ways between oil and paper. An oil sample goes to a laboratory titration to IEC 62021 or ASTM D974, which gives one total acidity value for the oil in mg KOH per gram and does not say which acids are present or how much sits in the paper. A side panel lists what to trend with acidity: interfacial tension, inhibitor content, water and relative saturation, colour and dissipation factor, carbon monoxide and dioxide from DGA and furans, and using the same method every time.'
image_width: 1600
image_height: 900
image_caption: 'Where the acids in a transformer go, and what to trend with acidity. Partitioning figures from Ingebrigtsen and colleagues (IEEE CEIDP 2004). Simplified, not to scale. Original diagram by Rombo AI.'
excerpt: 'What the transformer oil acidity test measures, how IEC 62021 and ASTM D974 differ, why small acids matter for the paper, and how to read a rising acidity with interfacial tension, inhibitor, water and furans.'
markdown_content: |-
  ## TL;DR

  - **Acidity is a total, not a list of acids.** The titration reports the potassium hydroxide needed to neutralise one gram of oil, in mg KOH/g, without saying which acids are present.
  - **The method belongs on the report.** IEC 62021 (potentiometric or colourimetric) and ASTM D974 (colour indicator) give results of the same magnitude, not identical ones.
  - **Small acids matter most for the paper.** Formic, acetic and levulinic acids move into the cellulose and, with water, speed up its ageing. Larger acids stay mostly in the oil.
  - **A modest oil acidity does not prove the paper is healthy.** In aged transformers, the acids that attack the paper are concentrated in the paper, not in the oil sample.
  - **Read the trend with interfacial tension, inhibitor, water, carbon oxides and furans.** Any faster or model-based estimate has to be validated against the titration.

  Acidity, also called neutralization number or acid number, is a routine test on insulating oil. New oil has almost none, and the value climbs as the oil oxidises, which is why our [transformer oil testing guide](/blog/transformer-oil-testing-properties-methods-nmr) lists it among the ageing tests. This note goes further: how the methods differ, what the number includes, and why the acids that matter most for the paper are the ones an oil test sees least.

  ## What the test measures

  A weighed sample is dissolved in a solvent and titrated with alcoholic potassium hydroxide. The number counts more than organic acids: [IEC 62021-1](https://standards.iteh.ai/catalog/standards/iec/09abc3d8-bc72-48b7-8664-c8bf799d7cc5/iec-62021-1-2003) lists phenolic compounds, some oxidation products, resins, organometallic salts and additives among the acidic constituents.

  The IEC and ASTM documents agree on its purpose: it shows relative change during oxidising use and supports quality control of new oil, but it does not predict how corrosive the oil will be in service. [ASTM D974](https://store.astm.org/d0974-22.html) adds that limits for condemning an oil in service have to be set empirically.

  ## IEC 62021 and ASTM D974 compared

  | Method | How the end point is found | Scope | Points to note |
  | --- | --- | --- | --- |
  | IEC 62021-1:2003 | Automatic potentiometric titration with a glass electrode, to a fixed pH | Unused and used mineral insulating oils | No colour judgement; accepted alongside IEC 62021-2 in IEC 60296:2020 |
  | IEC 62021-2:2007 | Colour change of an Alkali Blue 6B indicator, blue to red | Unused and used mineral insulating oils | Reference method for acidity in IEC 60296:2020; the end-point colour shifts in darker oils |
  | IEC 62021-3:2014 | Method A potentiometric, Method B colourimetric | Unused and used non-mineral insulating oils | Named for natural esters in IEC 62975:2021, which has its own limits |
  | ASTM D974-22 | Colour-indicator titration in toluene and isopropyl alcohol | Petroleum products and lubricants | The neutralization number method in ASTM D3487 (2016 edition); end point unclear in very dark oils |
  | ASTM D664-24 | Potentiometric titration | Petroleum products, lubricants, biodiesel | Its Method A precision statement starts at 0.5 mg KOH/g, far above new insulating oil |

  **Colour or electrode.** In IEC 62021-2 the indicator changes colour at about pH 9.5; the potentiometric method titrates to a higher fixed pH. The [IEC 62021-2 scope](https://standards.iteh.ai/catalog/standards/iec/fb0d663a-d057-4979-a2dc-4c1f2e1c3666/iec-62021-2-2007) notes that results are generally of the same magnitude and that the potentiometric method can read slightly higher above about 0.3 mg KOH/g. ASTM notes for [D664](https://store.astm.org/d0664-24.html) and D974 that their results need not agree numerically.

  **Specification limits.** For new mineral oil, IEC 60296:2020 sets a maximum of 0.01 mg KOH/g, with IEC 62021-2 as the reference method, as [summarised in Transformers Magazine](https://hrcak.srce.hr/file/363648). The 2016 edition of [ASTM D3487](https://store.astm.org/d3487-16e01.html), since revised, set 0.03 mg KOH/g by D974. For oil in service, [IEC 60422:2024](https://webstore.iec.ch/en/publication/66421) has a clause on acidity and gives ranges by equipment category; read them from the edition your organisation applies. Our guide to [reading IEC 60422 results](/blog/iec-60422-transformer-oil-condition) shows how acidity sits alongside the other tests in a condition assessment.

  Total acid number in crude oil is a different context, with much higher values and a darker matrix; see our note on [API gravity, sulfur and TAN](/blog/api-gravity-sulfur-tan-crude-oil-one-workflow) and our [comparison of ASTM D664, D974 and D8045 for crude oil TAN](/blog/tan-crude-oil-astm-d664-d974). For insulating oil, keep one method for the life of the trend and state it on every report.

  ## Why the acids matter more than the number

  **Acids come from the oil and from the paper.** Oil oxidises with oxygen and heat; in inhibited oil the antioxidant is consumed first, and the [EA Technology guide to oil tests](https://eatechnology.com/media/iiqdwibb/quick-guide-oil-test-information.pdf) notes that degradation speeds up once it is depleted. In ageing experiments at SINTEF, [Lundgaard and colleagues](https://doi.org/10.1109/TPWRD.2003.820175) found that Kraft and thermally upgraded paper both produce acids, that moisture promotes acid hydrolysis by helping carboxylic acids dissociate, and that Kraft paper releases water as it ages, so its ageing accelerates itself.

  **Small acids go to the paper.** [Ingebrigtsen and colleagues](https://doi.org/10.1109/CEIDP.2004.1364236) measured how five carboxylic acids divide between oil and Kraft paper. Formic, acetic and levulinic acids strongly favoured the cellulose, while stearic and naphthenic acids stayed mostly in the oil. In service-aged transformers, these hydrophilic acids made up only about 10–15% of the oil's acidity, yet their concentration in the cellulose was about a hundred times higher.

  **Small acids and water together age the paper.** [Lundgaard, Hansen and Ingebrigtsen](https://doi.org/10.1109/TDEI.2008.4483475) added five carboxylic acids to mineral oil at a neutralization value of 0.4 mg KOH/g and equilibrated Kraft paper with it. The lighter the acid, the more the paper absorbed, and low-molecular-weight acids and moisture together accelerated paper ageing; high-molecular-weight acids had almost no effect. The authors concluded that standard acidity tests miss this and proposed a water-rinsing method for the water-soluble acids. Comparing the three small acids at 115 °C, [Kouassi, Fofana and colleagues](https://www.mdpi.com/1996-1073/11/6/1465) found that formic acid caused the fastest loss of degree of polymerisation, building on the group's [ISH 2017 study](https://www.e-cigre.org/publications/detail/ish2017-514-impact-of-acidity-on-the-degradation-of-the-solid-insulation-of-power-transformer).

  **Larger acids stay in the oil,** where continuing oxidation can lead to sludge: a [review in Energies](https://www.mdpi.com/1996-1073/16/1/488) notes that acidic and polar ageing products can form sludge that hinders heat transfer from the windings.

  ## Reading the trend, not the single value

  Interfacial tension falls early in ageing and then levels off, according to the EA Technology guide, so read it with acidity. CIGRE WG D1.70 (Technical Brochure 927) uses [inhibitor consumption as an ageing marker](https://electra.cigre.org/334-june-2024/technical-brochures/new-laboratory-methodologies-for-investigating-of-insulating-liquids-further-developments-in-key-functional-properties.html) alongside acidity, interfacial tension and dissipation factor. [Doble](https://www.doble.com/assessing-transformer-condition-part-3/) treats a large swing in acidity between tests as a concern, because the value normally changes only with ageing, gross contamination or over-processing.

  | Acidity pattern | What it can mean | Next check |
  | --- | --- | --- |
  | Rising steadily, interfacial tension falling, inhibitor depleting | Oil oxidation, with less protection left | Inhibitor content (IEC 60666); criteria for re-inhibiting or reclaiming in IEC 60422; shorter interval |
  | Rising together with water and carbon oxides | Acids and water together, the combination that accelerated paper ageing in the studies above | Karl Fischer and relative saturation; CO and CO2 trend (IEC 60599); furans (IEC 61198) |
  | Low or stable, furans rising | Paper ageing from heat and water, or small acids held in the paper | Water and relative saturation; load and temperature history; CO and CO2 trend |
  | Step change between two samples | Contamination, top-up with another oil, processing, or a change of method or laboratory | Sampling record (IEC 60475), maintenance log, method on both reports; resample |
  | Falls after reclaiming or an oil change | The oil is cleaner; the acid held in the paper is not in the sample | Keep trending acidity, interfacial tension and furans after treatment |

  Two caveats. In the SINTEF experiments, 2-furfural came from Kraft but not from thermally upgraded paper, so flat furans do not prove the paper is fine. And the same ppm of water can mean very different saturation in new and aged oil, as our [application note on water in transformer oil](/blog/water-content-transformer-oil-karl-fischer) shows.

  ## Illustrative example: same acidity, different conclusions

  The values are hypothetical, not from a real unit; compare real results with the limits for your equipment category in IEC 60422. Two mineral-oil transformers report the same acidity by IEC 62021-1, say 0.10 mg KOH/g, up from the previous sample.

  - **Unit A** is sealed. Water is low and stable, interfacial tension has fallen, the inhibitor is nearly gone, and CO, CO2 and furans are flat. This points to oil oxidation: check the IEC 60422 criteria for re-inhibiting or reclaiming and shorten the interval.
  - **Unit B** breathes freely. Water has risen at a similar oil temperature, CO and CO2 are climbing and 2-furfural has doubled. This suggests acids and water acting on the paper. The oil result cannot show what the paper holds, so the next steps are drying, a closer furan trend and a paper assessment at the next outage.

  Same number, two actions, and breakdown voltage might pass in both cases: our [breakdown voltage note](/blog/transformer-oil-breakdown-voltage) explains why.

  ## Where an NMR-based property panel fits

  Where a reported acidity value is needed, it stays with the titration.

  Rombo AI Platform is designed to estimate several properties from one benchtop NMR scan and to flag samples that move away from their own history. Acid groups are a tiny fraction of the hydrogen in an oil: our crude oil note estimates about one hydrogen in 7,000 at 1.0 mg KOH/g, and new insulating oil is specified a hundred times lower. An NMR estimate of acidity would rely on correlated ageing features, and published evidence on NMR for transformer oil is limited. We treat it as a hypothesis until it passes validation on paired samples against the titration, with acceptance metrics agreed in advance, as our guide to [validating a spectroscopic property model against ASTM methods](/blog/validating-spectroscopic-property-model-astm-reference-methods) describes. The plausible role is screening between titrations, so the next test is chosen sooner.

  The [transformer oil monitoring use case](/use-cases/transformer-oil-monitoring/) shows how such a workflow can be structured. To test it on your own oils and reference methods, start with a [feasibility review](/nmr-feasibility/). To receive new guides like this one, subscribe to the Rombo AI newsletter at the bottom of this page.

  ## FAQ

  ### What is a normal acidity for transformer oil?
  New mineral oil is specified at 0.01 mg KOH/g or less in IEC 60296:2020. For oil in service, IEC 60422 gives ranges by equipment category, and the trend for each unit says more than any single value.

  ### Are IEC 62021 and ASTM D974 results interchangeable?
  Not exactly. They are generally of the same magnitude, and the potentiometric method can read slightly higher above about 0.3 mg KOH/g. Keep one method per unit and state it on the report.

  ### Does low acidity mean the paper is in good condition?
  Not necessarily. The small acids that attack the paper concentrate in the cellulose and are a minor part of the oil's acidity. Assess the paper with water, carbon oxides from DGA and furans.
---
