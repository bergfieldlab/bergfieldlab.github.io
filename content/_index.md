---
title: ""
summary: ""
date: 2026-03-09
type: landing

sections:
  # 1. Hero: image carousel on the left, headline and two links on the right
  - block: markdown
    design:
      spacing:
        padding: ['2.5rem', '0', '2.5rem', '0']
    content:
      title: ""
      text: |
        <div class="home-hero">
        <div class="home-hero-media">
        {{< research-carousel >}}
        </div>
        <div class="home-hero-text">
        <h1>Quantum transport at the molecular scale</h1>
        <p class="home-intro">We study how quantum interference shapes the flow of charge, heat, spin, and information through molecules and nanoscale devices.</p>
        <p class="home-links"><a href="/research/">Research&nbsp;→</a> <a href="/members/">Meet the group&nbsp;→</a></p>
        </div>
        </div>

  # 2. Research areas, recent work, news, contact
  - block: markdown
    design:
      spacing:
        padding: ['0', '0', '2rem', '0']
    content:
      title: ""
      text: |
        <div class="home-themes">
        <a class="home-theme" href="/research/#manybody">
        <h2>Quantum interference</h2>
        <p>We uncover how quantum interference controls electron, heat, and spin transport through molecules.</p>
        </a>
        <a class="home-theme" href="/research/#thermoelectrics">
        <h2>Thermoelectric transport</h2>
        <p>We explore how molecular design and quantum effects enable efficient charge–heat conversion at the nanoscale.</p>
        </a>
        <a class="home-theme" href="/research/#cavity">
        <h2>Light and matter</h2>
        <p>We investigate light–matter interactions in molecules and nanoscale devices and their impact on transport.</p>
        </a>
        </div>

        <div class="home-row">
        <h2>Recent work</h2>
        <p class="home-row-links">
        <a href="https://doi.org/10.1021/acs.nanolett.4c04439">Conductance and thermopower&nbsp;→<small>Nano Letters (2024)</small></a>
        <a href="https://doi.org/10.1021/acsnano.4c01297">Spin-dependent thermoelectric response&nbsp;→<small>ACS Nano (2024)</small></a>
        </p>
        </div>

        <div class="home-row">
        {{< newslist limit="2" >}}
        </div>

        <p class="home-foot">
        Justin P. Bergfield, Professor of Physics · Department of Physics, Illinois State University ·
        <a href="mailto:jpbergf@ilstu.edu">jpbergf@ilstu.edu</a> ·
        <a href="https://scholar.google.com/citations?user=k2J0GZYAAAAJ" target="_blank" rel="noopener">Google Scholar</a><br>
        Supported by the National Science Foundation (PHY-2412920, DMR-1809024), the Air Force Research Laboratory, and Illinois State University.
        <a href="/research/#funding">Funding&nbsp;→</a>
        </p>
---
