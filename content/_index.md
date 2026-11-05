---
title: ""
summary: ""
date: 2026-03-09
type: landing

sections:
  # 1. Name, one-paragraph introduction, two links, carousel
  - block: markdown
    design:
      spacing:
        padding: ['2.5rem', '0', '2rem', '0']
    content:
      title: ""
      text: |
        <div class="home-tagline-block">
          <h1>Bergfield Research Group</h1>
          <p class="home-intro">
          We study how electrons carry charge, heat, spin, and information through molecules and
          nanoscale devices. Our theoretical work asks how quantum interference shapes transport
          and thermoelectric response.
          </p>
          <p class="home-sub">Quantum transport theory · Department of Physics · Illinois State University</p>
          <p class="home-actions">
            <a class="home-action primary" href="/research/">Explore our research</a>
            <a class="home-action" href="/members/">Meet the group</a>
          </p>
        </div>
        {{< research-carousel >}}

  # 2. Four research themes, one sentence each
  - block: markdown
    design:
      spacing:
        padding: ['2rem', '0', '2.5rem', '0']
    content:
      title: ""
      text: |
        <div class="research-cards">
          <a class="research-card" href="/research/#manybody">
            <img src="/media/research/multimode_benzene_pt.jpg" alt="A benzene molecule between two platinum electrodes">
            <div class="research-card-body">
              <div class="research-card-kicker">Theme 1</div>
              <h3>Many-body theory of quantum transport</h3>
              <p>How interactions and coherence shape charge and heat flow through a single molecule.</p>
            </div>
          </a>
          <a class="research-card" href="/research/#thermoelectrics">
            <img src="/media/research/supernode_cross_conjugated.jpg" alt="A cross-conjugated molecule between gold electrodes">
            <div class="research-card-body">
              <div class="research-card-kicker">Theme 2</div>
              <h3>Quantum-enhanced thermoelectrics</h3>
              <p>Using quantum interference to enhance thermoelectric response, and thermopower to image it.</p>
            </div>
          </a>
          <a class="research-card" href="/research/#cavity">
            <img src="/media/research/ppe_wire.jpg" alt="A polyphenylene ether wire between gold electrodes">
            <div class="research-card-body">
              <div class="research-card-kicker">Theme 3</div>
              <h3>Cavity QED and transport</h3>
              <p>Molecular junctions inside optical cavities, where transport and light must be treated together.</p>
            </div>
          </a>
          <a class="research-card" href="/research/#information">
            <img src="/media/research/maxwell_demon.jpg" alt="Maxwell's demon">
            <div class="research-card-body">
              <div class="research-card-kicker">Theme 4</div>
              <h3>Quantum transport and information</h3>
              <p>What a measurement can learn from a quantum conductor, and what it costs to erase it.</p>
            </div>
          </a>
        </div>

  # 3. Recent highlights
  - block: markdown
    design:
      spacing:
        padding: ['2.5rem', '0', '2.5rem', '0']
    content:
      title: ""
      text: |
        {{< newslist limit="3" >}}

  # 4. Featured publications
  - block: collection
    id: featured_publications
    content:
      title: Featured Publications
      filters:
        folders:
          - featured_publications
    design:
      spacing:
        padding: ['2.5rem', '0', '2.5rem', '0']
      view: article-grid
      columns: 2

  # 5. Contact strip
  - block: markdown
    design:
      spacing:
        padding: ['2rem', '0', '2.5rem', '0']
    content:
      title: ""
      text: |
        <div class="home-pi">
          <div class="home-pi-text">
            <h2>Justin P. Bergfield</h2>
            <p class="home-pi-role">Professor of Physics, Illinois State University</p>
            <p>
            <a href="/about/">About →</a> &nbsp;·&nbsp;
            <a href="/members/">Group members →</a> &nbsp;·&nbsp;
            <a href="mailto:jpbergf@ilstu.edu">jpbergf@ilstu.edu</a> &nbsp;·&nbsp;
            <a href="https://scholar.google.com/citations?user=k2J0GZYAAAAJ" target="_blank" rel="noopener">Google Scholar</a>
            </p>
            <p class="home-funding">
            Supported by the National Science Foundation (PHY-2412920, DMR-1809024), the Air Force Research Laboratory, and Illinois State University.
            <a href="/research/#funding">Funding →</a>
            </p>
          </div>
        </div>
---
