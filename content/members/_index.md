---
title: 'People'
aliases: ['/about/']
summary: ''
date: 2022-10-24
type: landing

design:
  spacing: '1.5rem'

sections:
  - block: markdown
    design:
      spacing:
        padding: ['1.5rem', '0', '0', '0']
    content:
      title: ""
      text: |
        <div class="page-hero" style="--hero:url('/media/hero/hall-clouds.jpg'); --hero-pos:center 58%; --hero-tint:rgba(0,33,71,0.30);">
          <div class="page-hero-content">
            <h1>People</h1>
            <p>The group, its principal investigator, and how to work with us</p>
          </div>
        </div>

  - block: resume-biography-3
    content:
      username: me
      text: ''
      button:
        text: Download CV
        url: uploads/bergfield-cv.pdf
      headings:
        about: ''
        education: ''
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: large
        shape: rounded
      spacing:
        padding: ['1.5rem', '0', '1.5rem', '0']

  - block: markdown
    content:
      title: ''
      subtitle: ''
      text: |-
        <h2 class="members-h2">Graduate students</h2>
        <!-- Photos: add <img class="member-photo" src="/media/members/<name>.jpg" alt=""> as the first line of a card. -->
        <div class="member-grid">
          <div class="member-card">
            <h3>Eren Erdoğan</h3>
            <div class="member-role">M.S. Physics · 2025–present</div>
            <p>Decoherence, thermodynamics, and information in quantum transport.</p>
            <p class="member-pubs">First author, <em>J. Chem. Phys.</em> <strong>163</strong> (2025).</p>
          </div>
          <div class="member-card">
            <h3>Joshua Klein</h3>
            <div class="member-role">M.S. Physics · 2025–present</div>
            <p>Cavity QED and molecular transport; Raman signatures of quantum interference.</p>
          </div>
        </div>
        <h2 class="members-h2">Undergraduate researchers</h2>
        <div class="member-grid">
          <div class="member-card">
            <h3>Helen Jilek</h3>
            <div class="member-role">Physics, Illinois State · 2025–present</div>
            <p>Scanning thermopower as a quantum-transport interferogram; thermoelectric DNA sensing.</p>
            <p class="member-pubs">Manuscript in preparation.</p>
          </div>
          <div class="member-card">
            <h3>Makayla Dudley</h3>
            <div class="member-role">Physics, Illinois State · 2025–present</div>
            <p>Why thermopower is robust to fluctuations in molecule–electrode coupling.</p>
            <p class="member-pubs">Manuscript in preparation.</p>
          </div>
          <div class="member-card">
            <h3>Jacob Niles</h3>
            <div class="member-role">Illinois State · 2026–present</div>
            <p>Joined summer 2026.</p>
          </div>
          <div class="member-card">
            <h3>Sadhvik Paladugu</h3>
            <div class="member-role">Electrical Engineering, George Mason · 2026</div>
            <p>Machine-learning identification of quantum interference from transport statistics.</p>
          </div>
          <div class="member-card">
            <h3>Sarayu Parsi</h3>
            <div class="member-role">Electrical Engineering, UIUC · 2026</div>
            <p>Machine-learning identification of quantum interference from transport statistics.</p>
          </div>
        </div>
        <h2 class="members-h2">High-school researchers</h2>
        <div class="member-grid">
          <div class="member-card">
            <h3>Dhruv Marlapaty</h3>
            <div class="member-role">Normal Community High School · 2026</div>
            <p>Machine learning on simulated conductance and thermopower data.</p>
          </div>
          <div class="member-card">
            <h3>Vivaan Menon</h3>
            <div class="member-role">Normal Community High School · 2026</div>
            <p>A spatially local probe of spin transport in nanoscale systems.</p>
          </div>
        </div>
        <h2 class="members-h2">Alumni</h2>
        <!-- From CV student presentations; add degrees/years and where they went as you have them. -->
        <ul class="alumni-list">
          <li><strong>Runa X. Bennett</strong> (2019–2024) — quantum interference enhancement of the spin thermopower; first author, <em>ACS Nano</em> <strong>18</strong>, 11876 (2024).</li>
          <li><strong>S. Inui</strong> (2018) — emergence of Fourier's law; first author, <em>ACS Nano</em> <strong>12</strong>, 4304 (2018).</li>
          <li><strong>R. Wasler</strong> (2023)</li>
          <li><strong>D. Mueller</strong> (2019–2020)</li>
          <li><strong>C. Sams</strong> (2019)</li>
          <li><strong>C. Sellers</strong> (2016–2018)</li>
          <li><strong>C. Olsen</strong> (2018)</li>
          <li><strong>G. Mabrey</strong> (2016–2017)</li>
          <li><strong>J. Chaves</strong> (2016–2017)</li>
          <li><strong>A. Rahe</strong> (2017)</li>
        </ul>
    design:
      columns: '1'
      spacing:
        padding: ['1rem', '0', '2rem', '0']
  - block: markdown
    content:
      title: ''
      subtitle: ''
      text: |-
        <div class="about-work">
        <h2 id="work-with-us">Working with us</h2>

        <h3 id="students">Students</h3>
        <p>
          I take students at every level, from high school through the M.S., and everyone works on a real problem
          with a real chance of becoming a paper. Several current and former group members are authors on published work.
        </p>
        <p>
          You do not need to have taken quantum mechanics yet, and you do not need to arrive knowing how to program.
          What helps is curiosity about how nature actually works, some tolerance for being stuck, and a willingness
          to learn MATLAB or Python along the way. Projects range from analytic theory to large-scale simulation to
          machine learning on transport data, so there is usually something that matches what you want to get better at.
        </p>
        <p>
          What you can expect: regular one-on-one meetings, a group that talks to each other, the chance to present
          at ISU research symposia and at national meetings, and help applying for REU positions, fellowships, and
          graduate school.
        </p>
        <p>
          <strong>Illinois State undergraduates:</strong>
          <a href="mailto:jpbergf@ilstu.edu">email me</a> with a sentence or two about what interests you and when
          you are free to meet.
          <strong>Prospective M.S. students:</strong> apply to the ISU Physics M.S. program, name me in your
          application, and <a href="mailto:jpbergf@ilstu.edu">send me a note</a> so I know to look for it.
          <strong>High-school students:</strong> summer projects are possible and usually start with a conversation
          in the spring.
        </p>

        <h3 id="collaborators">Experimental and theory groups</h3>
        <p>
          Most of our papers start from something that can be measured. We can provide many-body transport
          calculations for specific molecules and junction geometries, predictions for conductance, thermopower,
          and optical response, and help interpreting data where quantum interference or electron correlations
          matter. If you have a measurement that does not look the way it should, or an experiment you are deciding
          whether to build, I would like to hear about it.
        </p>

        <h3 id="partners">Industry and laboratory partners</h3>
        <p>
          Before coming to Illinois State I worked as an engineer and research scientist at Raytheon and as a
          research scientist at the Air Force Research Laboratory, and the group has since carried out six
          sponsored research projects for AFRL's Sensors Directorate. We are well suited to focused modeling and
          design studies: screening molecular and nanoscale device concepts, working out what quantum interference
          can and cannot deliver for thermoelectric, dielectric, and optoelectronic performance, and doing it with
          students who go on to technical careers.
        </p>

        <h3 id="contact">Contact</h3>
        <p>
          <a href="mailto:jpbergf@ilstu.edu">jpbergf@ilstu.edu</a><br>
          Department of Physics, Moulton Hall<br>
          Illinois State University, Normal, Illinois
        </p>
        </div>
    design:
      columns: '1'
---
