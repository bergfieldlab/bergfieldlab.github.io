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

  # 2. Research areas (any number), recent work, news, contact
  - block: markdown
    design:
      spacing:
        padding: ['0', '0', '2rem', '0']
    content:
      title: ""
      text: |
        <div class="home-themes">
        <a class="home-theme" href="/research/#energy">
        <h2>Quantum-enhanced energy conversion</h2>
        <p>We use quantum interference to control how molecules turn heat into electricity and spin currents, and electrical current into light.</p>
        </a>
        <a class="home-theme" href="/research/#information">
        <h2>Quantum information and thermodynamics</h2>
        <p>We ask what transport measurements reveal about a quantum system, and what it costs to lose that information.</p>
        </a>
        <a class="home-theme" href="/research/#theory">
        <h2>Many-body quantum transport theory</h2>
        <p>We develop theory and computational methods for interacting electrons in open, nonequilibrium quantum systems.</p>
        </a>
        </div>

        <div class="home-row">
        <h2>Recent work</h2>
        <div class="home-papers">
        <a class="home-paper" href="https://doi.org/10.1063/5.0295479">
        <img src="/media/papers/jcp-dephasing-2025.jpg" alt="Journal of Chemical Physics, volume 163, 2025.">
        <span><span class="home-paper-title">When dephasing fails&nbsp;→</span><small>Thermodynamic consequences of decoherence models in quantum transport. J. Chem. Phys. (2025)</small></span>
        </a>
        <a class="home-paper" href="https://doi.org/10.3390/e27101040">
        <img src="/media/papers/entropy-series-2025.jpg" alt="Conductance and thermopower of junctions with one to four cross-conjugated units in series.">
        <span><span class="home-paper-title">Cross-conjugated units in series&nbsp;→</span><small>Thermoelectric enhancement of series-connected cross-conjugated molecular junctions. Entropy (2025)</small></span>
        </a>
        <a class="home-paper" href="https://doi.org/10.3390/e27101000">
        <img src="/media/papers/entropy-supernodes-2025.jpg" alt="Transmission through two molecular junctions with a dephasing probe attached, showing interference nodes.">
        <span><span class="home-paper-title">Supernodes and dephasing&nbsp;→</span><small>Quantum interference supernodes, thermoelectric enhancement, and the role of dephasing. Entropy (2025)</small></span>
        </a>
        <a class="home-paper" href="https://doi.org/10.3390/quantum7040045">
        <img src="/media/papers/qrep-nand-2025.jpg" alt="Conductance and thermopower of a molecular logic gate for each input state.">
        <span><span class="home-paper-title">A molecular quantum NAND tree&nbsp;→</span><small>Many-body effects in a molecular quantum NAND tree. Quantum Reports (2025)</small></span>
        </a>
        <a class="home-paper" href="https://doi.org/10.1021/acs.nanolett.4c04439">
        <img src="/featured_publications/nanolett-2024/featured.jpg" alt="Conductance and thermopower histograms and their joint distribution, used to identify quantum interference.">
        <span><span class="home-paper-title">Conductance and thermopower&nbsp;→</span><small>Identifying quantum interference from joint conductance–thermopower statistics. Nano Letters (2024)</small></span>
        </a>
        <a class="home-paper" href="https://doi.org/10.1021/acsnano.4c01297">
        <img src="/featured_publications/acsnano-2024/featured.jpg" alt="Spin-resolved transmission and thermopower, and the spin thermopower as a function of spin splitting.">
        <span><span class="home-paper-title">Spin-dependent thermoelectric response&nbsp;→</span><small>Quantum interference enhancement of the spin thermopower. ACS Nano (2024)</small></span>
        </a>
        </div>
        <p class="home-row-more"><a href="/publications/">All publications&nbsp;→</a></p>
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
