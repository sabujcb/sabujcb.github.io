---
layout: portfolio-home
title: About
permalink: /
description: Academic and technical portfolio of Sabuj C. Bhowmick, Project Researcher and MSc Data Analytics student at the University of Turku.
nav: false
---

<section class="academic-overview" aria-labelledby="about-heading">
  <div>
    <div class="academic-section-heading">
      <p class="academic-eyebrow">About</p>
      <h2 id="about-heading">From public health to computational biology</h2>
    </div>
    <div class="academic-about-copy">
      <p>
        I’m an MSc student in Data Analytics at the University of Turku. My training in statistics, mathematical sciences,
        public health and IoT engineering shapes how I approach a dataset. I start by asking how the measurements
        were collected and which patients or settings a model should generalize to.
      </p>
      <p>
        In my microbiome research, I compare Joint-RPCA implementations in R and Python. I check whether the two
        workflows retain the same samples and features before comparing their results.
        <a href="{{ '/research/' | relative_url }}">Explore the methods and code</a>
      </p>
    </div>
  </div>

  <aside class="academic-current" aria-labelledby="current-heading">
    <p class="academic-eyebrow">Current appointment</p>
    <h2 id="current-heading">Project Researcher</h2>
    <p>Data analytics for the NoveLyme project within the University of Turku Department of Computing.</p>
    <dl>
      <div>
        <dt>Research area</dt>
        <dd>Computational health data</dd>
      </div>
      <div>
        <dt>Graduate studies</dt>
        <dd>MSc ICT · Data Analytics</dd>
      </div>
      <div>
        <dt>Location</dt>
        <dd>Turku, Finland</dd>
      </div>
    </dl>
  </aside>
</section>

<section aria-labelledby="featured-heading">
  <div class="academic-section-heading">
    <p class="academic-eyebrow">Selected work</p>
    <h2 id="featured-heading">Featured projects</h2>
  </div>
  <div class="academic-card-grid">
    {% assign areas = "research,machine-learning,data-science" | split: "," %}
    {% for area in areas %}
      {% assign featured = site.projects | where: "category", area | sort: "featured_order" | first %}
      {% if featured %}
        <article class="academic-card">
          <span class="academic-eyebrow">{{ area | replace: "-", " " | capitalize }}</span>
          <h3><a href="{{ featured.url | relative_url }}">{{ featured.title | escape }}</a></h3>
          <p>{{ featured.description | escape }}</p>
        </article>
      {% endif %}
    {% endfor %}
  </div>
</section>

<section aria-labelledby="publications-heading">
  <div class="academic-section-heading">
    <p class="academic-eyebrow">Selected publications</p>
    <h2 id="publications-heading">Health research</h2>
  </div>
  <p>
    <strong>Acta Biomaterialia · 2021 · Co-author</strong><br>
    <a href="https://doi.org/10.1016/j.actbio.2021.03.047">Combined blockade of complement C5 and TLR co-receptor CD14 synergistically inhibits pig-to-human corneal xenograft induced innate inflammatory responses</a>
  </p>
  <p>
    <strong>Resuscitation · 2020 · ICARE group collaborator</strong><br>
    <a href="https://doi.org/10.1016/j.resuscitation.2019.12.030">Cardiac arrest: An interdisciplinary review of the literature from 2018</a>
  </p>
</section>

<section aria-labelledby="focus-heading">
  <div class="academic-section-heading">
    <p class="academic-eyebrow">Technical focus</p>
    <h2 id="focus-heading">Methods and tools</h2>
  </div>

  <div class="academic-card-grid">
    <article class="academic-card">
      <span class="academic-card-number" aria-hidden="true">01</span>
      <h3>Computational biology</h3>
      <p>Microbiome analysis, multi-omics integration, compositional data, Bioconductor, and Joint-RPCA workflows.</p>
    </article>
    <article class="academic-card">
      <span class="academic-card-number" aria-hidden="true">02</span>
      <h3>Machine learning and statistics</h3>
      <p>Predictive modeling, time-series analysis, group-aware validation, model comparison, and interpretation.</p>
    </article>
    <article class="academic-card">
      <span class="academic-card-number" aria-hidden="true">03</span>
      <h3>Research software</h3>
      <p>Python, R, SQL, Git/GitHub, automated testing, Quarto, documentation, and reproducible analytical pipelines.</p>
    </article>
  </div>
</section>

<section class="academic-closing" aria-labelledby="collaboration-heading">
  <div>
    <h2 id="collaboration-heading">Research and technical collaboration</h2>
    <p>
      I welcome research collaborations and PhD opportunities in computational biology, as well as projects in data science and machine learning engineering.
    </p>
  </div>
  <a class="academic-button academic-button-primary" href="{{ '/contact/' | relative_url }}">
    Contact me <span aria-hidden="true">→</span>
  </a>
</section>
