---
title: ''
draft: true   # About is retired for now; its content lives on the People page. Remove this line to bring the page back.
summary: ''
date: 2022-10-24
type: landing

design:
  spacing: '6rem'

sections:
  - block: markdown
    design:
      spacing:
        padding: ['1.5rem', '0', '0', '0']
    content:
      title: ""
      text: |
        <div class="page-hero" style="--hero:url('/media/hero/planetarium.jpg'); --hero-pos:center 60%; --hero-tint:rgba(0,33,71,0.30);">
          <div class="page-hero-content">
            <h1>About</h1>
            <p>Justin Bergfield, and how to work with the group</p>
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
