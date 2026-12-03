---
layout: products
title: "Free NMR feasibility review"
permalink: /nmr-feasibility/
seo_title: "Free NMR AI Feasibility Review for Lab Properties | Rombo AI"
description: "Tell us the properties you test, your ASTM or IEC methods and the precision you need. We assess fit per property and what data a pilot would need."
hero_eyebrow: "Industrial NMR · Free feasibility review"
hero_title: "Which of your lab properties can one benchtop NMR scan estimate?"
hero_subtitle: "The free feasibility review comes before any pilot. Tell us the properties you test, the reference methods you use and the precision you need. We tell you, property by property, whether NMR is a realistic route and what data a pilot would need."
hero_cta_label: "Request a free feasibility review"
hero_cta_link: "/contact/"
hero_cta_location: "feasibility_hero"
hero_secondary_cta_label: "What to prepare"
hero_secondary_cta_link: "#prepare"
---
<section class="container py-5" id="prepare">
  <h2>What the feasibility review is</h2>
  <p>A free technical assessment that comes before any pilot. For each property you care about, it answers one question: can it be estimated from a benchtop NMR scan with the precision your decision needs, and validated against the reference method you already use? An NMR estimate is a model prediction from the spectrum, not a direct measurement, so the review is about whether that prediction can earn a place next to your method.</p>
  <div class="row g-4 mt-2">
    <div class="col-md-4">
      <h3 class="h4">What you bring</h3>
      <ul>
        <li>The material and the properties you test today</li>
        <li>The reference methods behind them: ASTM, IEC or in-house</li>
        <li>The precision your decision needs</li>
        <li>Roughly how many samples you have with reference results, and whether NMR spectra exist for them</li>
      </ul>
      <p>No files are needed to start. A few lines in the contact form are enough.</p>
    </div>
    <div class="col-md-4">
      <h3 class="h4">What you get back</h3>
      <ul>
        <li>A fit assessment for each property: whether NMR is a realistic route, and why</li>
        <li>The data a pilot would need: paired samples with reference results, and the range they should cover</li>
        <li>Proposed acceptance criteria for each property, to agree before a pilot starts</li>
      </ul>
      <p>Enough to decide internally whether a pilot is worth running.</p>
    </div>
    <div class="col-md-4">
      <h3 class="h4">What it is not</h3>
      <p>The review is not a pilot and does not produce accuracy figures. Performance is measured during the pilot, on your samples, against your reference methods. If NMR is not the right tool for a property, we say so.</p>
      <p>If you already run NIR or PLS models that work well on a stable stream, keep them. The review looks at where NMR could add to them.</p>
    </div>
  </div>
  {% include ui/button.html href="/contact/" label="Discuss your samples" location="feasibility_prepare" %}
</section>

<section class="container pb-5" id="path">
  <h2>From feasibility to production</h2>
  <ol>
    <li><strong>Feasibility review, free.</strong> We review your properties, reference methods, required precision and available data, and tell you whether a pilot makes sense.</li>
    <li><strong>Pilot.</strong> Success criteria for each property are agreed before the pilot starts. Rombo AI Platform starts from <a href="{{ '/blog/rose_foundation_model_NMR_spectral_data' | relative_url }}">ROSE, our NMR foundation model</a>, published openly on GitHub and pre-trained on a large library of spectra, and calibrates it on your samples and reference results. Each property is then validated on samples the model has not seen, against your own ASTM or IEC methods.</li>
    <li><strong>Production.</strong> Only the properties that meet the agreed criteria move to production, on your instruments, with model versioning and audit logs. Integration with LIMS or plant systems is scoped after the pilot.</li>
  </ol>
  <p>Our guide to <a href="{{ '/blog/validating-spectroscopic-property-model-astm-reference-methods' | relative_url }}">validating a property model against ASTM reference methods</a> explains what acceptance criteria usually cover. Starting from a pre-trained model is designed to reduce the calibration data each property needs and to let models transfer across instruments and sites. Both are checked in the pilot, not assumed: see <a href="{{ '/blog/calibration-transfer-spectroscopy-models-break-instruments-change' | relative_url }}">why models break when instruments change</a>.</p>
</section>

<section class="container pb-5" id="questions">
  <h2>Three questions we often hear</h2>
  <div class="row g-4 mt-2">
    <div class="col-md-4">
      <h3 class="h5">“Our customers expect ASTM results, not model estimates.”</h3>
      <p>The reference method stays the reference, and certified results still come from it. A validated NMR estimate is designed as a pre-screening step between reference tests: it helps decide which samples need the full method first and can reduce how often routine tests have to run. The chemist keeps the decision.</p>
    </div>
    <div class="col-md-4">
      <h3 class="h5">“It sounds too experimental for our lab.”</h3>
      <p>That is why success criteria are agreed for each property before the pilot, and why validation runs against your own methods on samples the model has not seen. A property that does not meet them does not move to production.</p>
    </div>
    <div class="col-md-4">
      <h3 class="h5">“We do not have the capacity for a large project.”</h3>
      <p>Start small. A pilot can begin with a limited set of samples with reference results and spectra, for one or two properties, to test the first models before your lab commits more time.</p>
    </div>
  </div>
</section>

{% include conversion_cases.html %}

<section class="container pb-5">
  <h2>Background reading</h2>
  <p>Before the review, it can help to see <a href="{{ '/blog/benchtop-nmr-petroleum-labs' | relative_url }}">what benchtop NMR can and cannot measure in a petroleum lab</a> and <a href="{{ '/blog/nir-vs-nmr-crude-oil-analysis' | relative_url }}">where NIR and NMR each fit</a>. For an industrial example, <a href="{{ '/blog/usecase-crudeoil-refinery' | relative_url }}">read the refinery case study</a>, then explore the <a href="{{ '/product/' | relative_url }}">Rombo AI Platform</a>.</p>
</section>

<section class="container pb-5">
  <h2>Start with a few lines about your samples</h2>
  <p>Tell us the material, the properties you test, your reference methods and the precision you need. No files are required for the first request.</p>
  {% include ui/button.html href="/contact/" label="Request a free feasibility review" location="feasibility_closing" %}
</section>
