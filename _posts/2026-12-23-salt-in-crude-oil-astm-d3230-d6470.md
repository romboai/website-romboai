---
title: 'Salt in Crude Oil: ASTM D3230 vs D6470, and What the Result Tells the Desalter'
seo_title: 'Salt in Crude Oil: ASTM D3230 vs D6470 | Rombo AI'
date: 2026-12-23T05:00:00.000Z
last_modified_at: 2026-12-23T05:00:00.000Z
permalink: /blog/salt-in-crude-oil-astm-d3230-d6470
layout: article
author: 'Martina [Marketing Specialist, Rombo AI]'
image: /img/blog/salt-in-crude-oil-desalter-measurement-points.jpg
image_alt: 'Four-step map of where salt in crude oil is measured. Incoming crude: salt by ASTM D3230, a conductivity reading against a calibration curve, reported per volume in PTB or g/m³, answering whether the crude needs desalting. Desalter: D3230 at inlet and outlet, confirmed by ASTM D6470, in which chloride is extracted with water and titrated and reported in % m/m as NaCl, read together with outlet water by ASTM D4007 or D4928. Preheat train: chlorides hydrolyse to hydrochloric acid, magnesium chloride most readily, then calcium chloride, sodium chloride much less, so the same salt number can mean a different acid load. Crude unit overhead: chloride in the overhead water, with organic chlorides checked separately by ASTM D4929 on a naphtha cut because salt methods do not cover them.'
image_width: 1600
image_height: 900
image_caption: 'Salt numbers feed desalter and corrosion decisions; the method and unit belong with every value. Sources: ASTM D3230, D6470 and D4929 scope pages and previews; hydrolysis order from Londono (University of Alberta, 2007). Simplified. Original diagram by Rombo AI.'
excerpt: 'How ASTM D3230 and D6470 measure salt in crude oil, how to convert PTB to mg/kg, which method answers which desalter question, and what a salt number does not tell you about overhead chloride corrosion.'
description: 'ASTM D3230 and D6470 compared for salt in crude oil: how each works, how to convert PTB to mg/kg, and what the result means for the desalter.'
markdown_content: |-
  ## TL;DR

  - **Salt in crude is mostly chloride carried in brine.** Sodium chloride dominates; the smaller share of magnesium and calcium chlorides matters most for corrosion, because they hydrolyse to hydrochloric acid when the crude is heated.
  - **Two ASTM methods, two principles.** ASTM D3230 reads conductivity against a calibration curve and is quick. ASTM D6470 extracts the salts with water and titrates the chloride.
  - **The units differ.** D3230 reports per volume (PTB or g/m³), D6470 per mass (% m/m as NaCl). Comparing them needs the crude's density.
  - **A salt number is a desalter input, not a corrosion forecast.** The cation mix, water carryover and organic chlorides decide how much acid reaches the overhead.
  - **Salt stays with the reference method.** A proton NMR spectrum carries no direct signal for it; where NMR can help is the rest of the incoming-crude panel.

  Salt is on almost every crude assay and on the daily sheet of every desalter. It decides how hard a crude has to be washed, whether the desalter is doing its job and where to look when chloride shows up in the crude unit overhead. Two ASTM methods report it, and they do not measure quite the same thing. For where salt sits among the other crude tests, see our [crude oil analysis glossary](/blog/crude-oil-analysis-glossary) and our guide to [crude oil analysis across the refinery](/blog/crude-oil-analysis-refinery-process-economics).

  ## Where the salt comes from and why it matters

  Crude reaches the refinery with formation water, and sometimes seawater picked up in transport, dispersed through it as brine. An [Oil & Gas Journal article on crude-tower overhead corrosion](https://www.osti.gov/biblio/5394822) (vol. 91) puts most of the salt in that brine as sodium chloride, with about 10% as magnesium and calcium chlorides, and notes that these salts hydrolyse to hydrochloric acid in the presence of water and heat.

  They do not hydrolyse equally. A [University of Alberta thesis by Yissella Londono](https://era.library.ualberta.ca/items/4d0e7843-4520-4d16-b02a-07248a913762/download/8c4c6ba3-9026-4a3e-9da9-9586952be6d3) (2007) reviews earlier work that ranks the reactivity of the pure salts as magnesium, then calcium, with sodium far behind, and thermodynamic calculations in which sodium chloride conversion is unfavourable between 150 and 350 °C at atmospheric pressure. Two crudes with the same salt number can therefore load the overhead very differently.

  The [ASTM D3230 scope](https://store.astm.org/d3230-26.html) lists the consequences: excess chloride frequently raises corrosion rates in refining units and harms catalysts. The desalter, where wash water is mixed into the crude and separated again, is the first defence, and the same Oil & Gas Journal article calls effective desalting the most cost-effective way to control overhead corrosion.

  ## D3230 vs D6470 at a glance

  | | ASTM D3230 (electrometric) | ASTM D6470 (potentiometric) |
  | --- | --- | --- |
  | Principle | Conductivity of the crude dissolved in xylene and a mixed alcohol solvent, read against a calibration curve | Crude dissolved in hot xylene, salts extracted with alcohol, acetone and water, chloride titrated with silver nitrate |
  | Calibration | Standards of mixed chlorides: 70% NaCl, 20% MgCl₂, 10% CaCl₂ by default, or the crude's own proportions when known | Titrant of known concentration |
  | Reported as | g/m³ or PTB (pounds per 1,000 barrels), per volume | % m/m as NaCl, per mass |
  | Range in scope | About 3.5 to 500 mg/kg (1 to 150 PTB) | 0.0005 to 0.15% m/m (5 to 1,500 mg/kg) |
  | Also picks up | Any conductive material, including water, sediment and other inorganic chlorides | Other water-extractable halides, including salts from additives |
  | Main strength | Quick and convenient: suited to frequent desalter checks | Measures the chloride itself, with a wider upper range |
  | Main limit | An approximation tied to the calibration mix | Longer: heated extraction and sulfide removal before the titration |

  Sources: scope pages of [ASTM D3230-26](https://store.astm.org/d3230-26.html) and [ASTM D6470-26](https://store.astm.org/d6470-26.html); procedure details from the previews of [D3230-19](https://cdn.standards.iteh.ai/samples/103136/72b98927b02c45d18afb0ed62bed033c/ASTM-D3230-19.pdf) and [D6470-99(2020)](https://cdn.standards.iteh.ai/samples/106406/de4aec25f10b4ef6bfc8fa1d939d6415/ASTM-D6470-99-2020-.pdf).

  ## Which method for which question

  D3230 itself suggests confirming its results by hot-water extraction and titration, which is the route D6470 standardises. That gives a practical split:

  - **Routine checks on incoming crude and on desalter inlet and outlet: D3230.** It is fast, and for a desalter the trend matters more than the last digit. Keep the calibration mix fixed for a given crude family, or use the crude's known proportions as the standard allows, and record which one you used.
  - **Confirmation: D6470.** Use it for disputed results, unfamiliar crudes, outlet values near the bottom of the D3230 range, or a D3230 trend that does not match what the overhead shows.
  - **Products and used oils: D6470.** Its scope also covers estimating seawater contamination in used turbine oil and marine diesel fuel.

  Whichever you use, write the method and the unit next to the number. "Salt 4" without "PTB, D3230" is an incomplete result.

  ## Converting PTB and mg/kg

  One PTB is 453.6 g of salt in 1,000 barrels (158.99 m³), or 2.853 g/m³. To move from a volume basis to a mass basis, divide by the density:

  - mg/kg = PTB × 2.853 / density in kg/L
  - % m/m = mg/kg / 10,000

  For a crude of 0.87 kg/L, 1 PTB is about 3.3 mg/kg. The conversion changes the unit, not the basis of the measurement: D3230 still reports a conductivity reading expressed through its calibration mix, and D6470 still reports titrated chloride as NaCl.

  ## What the salt number does not tell you

  - **Which cation carries the chloride.** The same PTB with more magnesium chloride means more acid in the overhead. A new crude from a field with a different brine can raise overhead chloride while the salt number stays flat.
  - **How much water left the desalter.** Salt leaves the desalter in the brine that did not separate, so read outlet salt together with outlet water: centrifuge ([ASTM D4007](https://store.astm.org/d4007-22.html)) or Karl Fischer ([ASTM D4928](https://store.astm.org/d4928-26.html)).
  - **Organic chlorides.** According to [ASTM D4929](https://store.astm.org/d4929-24.html), they do not occur naturally in crude and come from contamination; they are measured on a naphtha fraction, and some survive distillation to form hydrochloric acid in hydrotreating or reforming reactors, where it cannot be effectively neutralised. D6470 targets water-extractable inorganic halides, not these.
  - **Whether the sample represented the tank.** Water and salt are not evenly spread through a tank. Our [crude oil sampling guide](/blog/crude-oil-sampling) covers ASTM D4057 and D4177, and our note on [tank stratification](/blog/crude-oil-tank-stratification) explains why a top sample can differ from a bottom one.

  ## Illustrative example: reading a desalter

  The values are hypothetical. A crude of 0.87 kg/L reads 20 PTB at the desalter inlet and 2 PTB at the outlet, both by D3230 with the same calibration.

  - **Removal:** (20 − 2) / 20 = 90%.
  - **Outlet on a mass basis:** 2 × 2.853 / 0.87 ≈ 6.6 mg/kg, or about 0.0007% m/m. That is just above the lower end of the D6470 range, so a confirmation is possible but close to its limit.

  Two weeks later, chloride in the overhead water rises while outlet salt still reads 2 PTB. A reasonable order of checks:

  1. **Confirm the outlet value by D6470.** A conductivity reading calibrated on one salt mix can under- or over-read a crude whose mix differs.
  2. **Look at the slate.** Has a crude with a magnesium- or calcium-rich brine entered the blend?
  3. **Check organic chlorides by D4929** on the naphtha, especially after a new crude source or a change of supplier.
  4. **Check the sampling point and procedure** before concluding that the desalter or the crude has changed.

  The overhead side, including wash water and neutralisation, belongs to the unit and corrosion engineers; the laboratory's job is to make sure the numbers they act on are the right ones.

  ## Where NMR fits, and where it does not

  Salt stays with D3230 and D6470. Chloride salts are inorganic, sit at mg/kg levels and travel with a dispersed water phase; a proton NMR spectrum of the oil carries no direct signal for them. That is why our guide to [benchtop NMR for petroleum labs](/blog/benchtop-nmr-petroleum-labs) keeps water, chlorides and metals with their reference methods.

  The same incoming-crude check usually also reports API gravity, sulfur and acid number, and those are properties a model can estimate from one benchtop NMR scan, as our notes on [API gravity, sulfur and TAN in one workflow](/blog/api-gravity-sulfur-tan-crude-oil-one-workflow) and [TAN by ASTM D664, D974 and D8045](/blog/tan-crude-oil-astm-d664-d974) explain. Rombo AI Platform is designed to estimate several crude properties from one scan and to benchmark each one against the customer's reference method, with acceptance metrics agreed before a pilot; our guide to [validating a spectroscopic property model against ASTM methods](/blog/validating-spectroscopic-property-model-astm-reference-methods) describes how. In a desalter-focused laboratory, the plausible role is to take the model-friendly properties off the queue, so that the methods with no substitute, salt among them, get the attention.

  The [crude oil monitoring use case](/use-cases/crude-oil-monitoring/) shows how the workflow is set up. To see which of your crude properties a model could support, start with a [feasibility review](/nmr-feasibility/). To receive new application notes like this one, subscribe to the Rombo AI newsletter at the bottom of this page.

  ## FAQ

  ### Are ASTM D3230 and D6470 results interchangeable?
  Not directly. D3230 reports a conductivity-based estimate per volume, tied to a calibration mix; D6470 reports titrated, water-extractable chloride per mass, as NaCl. Convert the units with the crude's density before comparing, and expect differences where the crude's salt mix differs from the calibration.

  ### What does PTB mean for crude oil?
  Pounds of salt per thousand barrels of crude. One PTB is 2.853 g/m³, or about 3.3 mg/kg for a crude with a density of 0.87 kg/L.

  ### Does a low salt result rule out overhead chloride corrosion?
  No. Magnesium and calcium chlorides hydrolyse more readily than sodium chloride, organic chlorides are not covered by salt methods, and overhead corrosion also depends on how the overhead system is washed and neutralised.
---
