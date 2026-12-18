---
layout: page
title: ""
permalink: /software/pyfem/
nav: false          # if you want it in the menu, depends on your nav setup
description: PyFEM, the open-source Python finite element code that accompanies the textbook Non-Linear Finite Element Analysis of Solids and Structures. Free for academic use.
---

<div class="fe-showcase">

  <!-- HERO SECTION -------------------------------------------------------- -->
  <section class="fe-hero">
    <div class="fe-hero-media"
         style="background-image: url('/assets/img/pyfem/pyfem_background.png');">
    </div>

    <div class="fe-hero-overlay"></div>

    <div class="fe-hero-content container">
      <img class="fe-hero-logo" src="/assets/img/pyfem/pyfem_logo.png" alt="PyFEM">
      <p class="fe-eyebrow">Open-source finite element code in Python</p>
      <h1 style="font-weight: 700;">Non-linear finite elements, written to be read.</h1>
      <p class="fe-hero-text">
        PyFEM is the finite element code that accompanies the textbook
        <em>Non-Linear Finite Element Analysis of Solids and Structures</em> (Wiley).
        The algorithms of the book are implemented in clear, compact Python, so students
        can follow the theory line by line, from the patch test to arc-length control,
        damage and delamination.
      </p>
      <p class="fe-hero-text">
        The same code is a full analysis environment for research and prototyping,
        with 25 element formulations, 25 material models and 12 solvers. PyFEM is free for
        academic use.
      </p>
      <div class="fe-hero-actions">
        <a href="/PyFEM/latest/" class="btn fe-btn-primary">📖 Read the manual</a>
        <a href="https://github.com/jjcremmers/PyFEM" class="btn fe-btn-ghost">💻 Source on GitHub</a>
      </div>
      <div class="fe-hero-badges">
        <span>🎓 Built for teaching</span>
        <span>📘 Companion to the textbook</span>
        <span>🆓 Free for academic use</span>
        <span>🐍 Python 3.9 – 3.14</span>
      </div>
    </div>
  </section>

  <!-- SECTION 1: ESSENTIALS ---------------------------------------------- -->
  <section class="fe-scroll-section">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">All the essentials</p>
        <h2>Solvers, elements <br>and material models</h2>
        <p class="fe-scroll-text">
          PyFEM covers linear and non-linear finite element analysis, from small strains to
          finite deformations, in 1D, 2D, axisymmetric and 3D settings. Each element, material
          and solver is a short Python class that implements one textbook formulation.
        </p>
        <ul class="fe-keypoints">
          <li><a href="/PyFEM/latest/elements/overview.html"><strong>Elements</strong></a>:
              small- and finite-strain continua, trusses, springs, Kirchhoff and Timoshenko beams,
              plates, Reissner–Mindlin and solid-like shells, interface, thermal and phase-field elements.</li>
          <li><a href="/PyFEM/latest/materials/overview.html"><strong>Materials</strong></a>:
              elasticity, isotropic and kinematic hardening plasticity, continuum damage, cohesive zone
              laws, visco-elasticity, visco-plasticity, crystal plasticity and composite failure criteria.</li>
          <li><a href="/PyFEM/latest/modules.html"><strong>Solvers</strong></a>:
              linear, Newton–Raphson, Riks arc-length, dissipated-energy control, explicit dynamics,
              modal and buckling eigenvalue analysis, staggered and reduced-order solvers.</li>
          <li><a href="/PyFEM/latest/modules.html"><strong>Input and output</strong></a>:
              readable input files, Gmsh meshes, VTK output for ParaView, HDF5, load–displacement graphs and restart files.</li>
        </ul>
      </div>
      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Fibre–epoxy micro-structure</div>
        <img src="/assets/img/pyfem/pyfem_composite.jpg"
             alt="Von Mises stress field in a two-fibre composite cell computed with PyFEM">
        <p class="fe-caption">
          A two-fibre composite cell meshed with Gmsh: von Mises stress on the deformed mesh,
          taken from PyFEM's VTK output
          (<a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/gmsh">examples/gmsh</a>).
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 2: EDUCATION ----------------------------------------------- -->
  <section class="fe-scroll-section fe-alt">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Learn by doing</p>
        <h2>Made for the classroom</h2>
        <p class="fe-scroll-text">
          PyFEM was written to teach the finite element method. The code favours readability over
          speed: the global solution loop, the element stiffness matrix and the stress update of a
          material model each fit on a single screen. Students can read how a method works and then
          run it.
        </p>
        <ul class="fe-keypoints">
          <li><strong>Readable input files.</strong> An analysis is a short text file that names the
              elements, materials and solver. To compare methods, students change one line.</li>
          <li><strong>Examples by chapter.</strong> Every example is stored under the chapter of the
              book that explains it, so exercises can follow the lectures.</li>
          <li><strong>Python all the way down.</strong> No compiled kernels or hidden routines. You can
              add a print statement or a breakpoint anywhere and inspect every vector and matrix.</li>
          <li><strong>Proven in teaching.</strong> PyFEM is used in courses at Eindhoven University of
              Technology, for example <a href="/courses/4mm00">Composite and Light Weight Materials</a>.</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">From input file to result</div>
        <img src="/assets/img/pyfem/pyfem_classroom.png"
             alt="PyFEM input file for the shallow truss example and the resulting snap-through load-displacement curve">
        <p class="fe-caption">
          The shallow truss from the book: about fifteen lines of input give the complete
          snap-through path, traced with Riks' arc-length method.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 3: THE BOOK ------------------------------------------------- -->
  <section class="fe-scroll-section">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Theory meets code</p>
        <h2>From textbook <br>to executable models</h2>
        <p class="fe-scroll-text">
          PyFEM is the companion code of
          <a href="https://www.wiley.com/en-us/Nonlinear+Finite+Element+Analysis+of+Solids+and+Structures%2C+2nd+Edition-p-9780470666449"><em>Non-Linear Finite Element Analysis of Solids and Structures</em></a>
          by René de Borst, Mike Crisfield, Joris Remmers and Clemens Verhoosel
          (John Wiley &amp; Sons, 2nd edition, 2012). The book gives the theory and PyFEM
          implements it, using the same notation and algorithms.
        </p>
        <ul class="fe-keypoints">
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch02">Chapter 2</a>: patch tests and the basic finite element loop</li>
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch03">Chapter 3</a>: geometric non-linearity and Newton–Raphson iterations</li>
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch04">Chapter 4</a>: arc-length control through limit points</li>
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch05">Chapter 5</a>: stress waves with explicit time integration</li>
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch06">Chapter 6</a>: continuum damage and strain softening</li>
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch09">Chapter 9</a>: Kirchhoff and Timoshenko beams and frames</li>
          <li><a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/ch13">Chapter 13</a>: interface elements and delamination</li>
        </ul>
        <p class="fe-scroll-text fe-note">
          Lecturers who adopt the book get a working code to go with it, free of charge.
        </p>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">The textbook · Wiley, 2nd edition</div>
        <a href="https://www.wiley.com/en-us/Nonlinear+Finite+Element+Analysis+of+Solids+and+Structures%2C+2nd+Edition-p-9780470666449">
          <img src="/assets/img/publication_preview/deborstbook_edge.png"
               alt="Cover of Non-Linear Finite Element Analysis of Solids and Structures">
        </a>
        <p class="fe-caption">
          R. de Borst, M.A. Crisfield, J.J.C. Remmers and C.V. Verhoosel,
          <em>Non-Linear Finite Element Analysis of Solids and Structures</em>,
          John Wiley &amp; Sons, 2012. ISBN 978-0-470-66644-9.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 4: NON-LINEAR MECHANICS ------------------------------------- -->
  <section class="fe-scroll-section fe-alt">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Serious mechanics</p>
        <h2>Robust non-linear analysis in pure Python</h2>
        <p class="fe-scroll-text">
          Large deformations, plasticity, damage, fracture and contact are all included. The
          path-following solvers trace snap-through, snap-back and softening behaviour, which
          load-controlled analyses cannot follow, so students see the instabilities that the
          theory predicts.
        </p>
        <ul class="fe-keypoints">
          <li><a href="/PyFEM/latest/solvers/RiksSolver.html">Riks arc-length</a> and
              <a href="/PyFEM/latest/solvers/DissipatedEnergySolver.html">dissipated-energy</a> path following</li>
          <li><a href="/PyFEM/latest/elements/interface.html">Interface elements</a> with cohesive zone
              laws (power law, Xu–Needleman, Thouless) for delamination and debonding</li>
          <li>Explicit dynamics, modal analysis and linear buckling</li>
          <li>Contact, phase-field fracture and thermo-mechanical coupling</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Peel test, section 13.2</div>
        <img src="/assets/img/pyfem/pyfem_nonlinear.png"
             alt="Delamination of a peel specimen modelled with interface elements in PyFEM, with the load-displacement path">
        <p class="fe-caption">
          The peel specimen delaminates as interface elements soften. Dissipated-energy control
          traces the entire softening branch, and the deformed meshes correspond to the three
          coloured points on the load path.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 5: EXTENSIBILITY -------------------------------------------- -->
  <section class="fe-scroll-section">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Built to extend</p>
        <h2>Research-ready and modular by design</h2>
        <p class="fe-scroll-text">
          A small core handles degrees of freedom, assembly and constraints. Everything else is a
          plug-in module that the input file selects by name. To add a new element, material,
          solver or output writer, you write one class. The rest of the code stays unchanged, which
          makes PyFEM well suited to MSc and PhD projects.
        </p>
        <ul class="fe-keypoints">
          <li><a href="/PyFEM/latest/develop/overview.html">Developer guide</a> with step-by-step
              instructions for <a href="/PyFEM/latest/develop/elements_dev.html">elements</a> and
              <a href="/PyFEM/latest/develop/materials_dev.html">materials</a></li>
          <li><a href="/PyFEM/latest/models/rve.html">RVE models</a> with periodic boundary conditions
              for multiscale studies</li>
          <li><a href="/PyFEM/latest/tutorials/gmsh_input_tutorial.html">Gmsh</a> meshes as input,
              with VTK and HDF5 output for ParaView and Python post-processing</li>
          <li>Automated test suite and a documented release for every version</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Architecture · Core and plug-ins</div>
        <img src="/assets/img/pyfem/pyfem_architecture.png"
             alt="PyFEM architecture: a small core with plug-in element, material, solver, I/O and model modules">
        <p class="fe-caption">
          The core and its plug-in modules. Each coloured block is a folder of independent Python
          classes that you can read, copy and change.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 6: DATA-DRIVEN / AI ----------------------------------------- -->
  <section class="fe-scroll-section fe-alt">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Data-driven mechanics</p>
        <h2>Ready for reduced-order models and AI</h2>
        <p class="fe-scroll-text">
          Because PyFEM is plain Python, it works directly with NumPy, SciPy and machine-learning
          frameworks. Simulations can be scripted, run step by step from Python, and set up for
          parameter studies from the command line. This makes PyFEM a convenient generator of
          training data for surrogate models.
        </p>
        <ul class="fe-keypoints">
          <li><a href="/PyFEM/latest/introduction/api.html">Python API</a> to run, pause and inspect
              an analysis step by step</li>
          <li>Command-line parameter overrides (<code>pyfem model.pro -p E=210000</code>) for
              parameter sweeps</li>
          <li><a href="/PyFEM/latest/io/ROMSnapshotWriter.html">Snapshot collection</a>, POD basis
              construction and a <a href="/PyFEM/latest/solvers/ReducedOrderSolver.html">reduced-order solver</a></li>
          <li>HDF5 output that can be loaded directly into data pipelines</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Projection-based reduced-order model</div>
        <img src="/assets/img/pyfem/pyfem_rom.png"
             alt="POD singular values and comparison of a reduced-order and full-order clamped beam solution in PyFEM">
        <p class="fe-caption">
          Snapshots from three training runs give a POD basis. With three modes, the reduced
          model reproduces the full 366-dof solution of a clamped beam to a relative error of
          3&nbsp;×&nbsp;10<sup>−5</sup>
          (<a href="https://github.com/jjcremmers/PyFEM/tree/main/examples/rom">examples/rom</a>).
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 7: VERSIONS, DOCUMENTATION & LICENCE ------------------------ -->
  <section class="fe-scroll-section" id="versions">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Free for academic use</p>
        <h2>Get PyFEM, <br>read the manual</h2>
        <p class="fe-scroll-text">
          PyFEM is open source and free of charge for teaching and academic research. It is
          released under the
          <a href="https://github.com/jjcremmers/PyFEM/blob/main/LICENSE">MIT licence</a>. Install it
          with <code>pip</code> in a few minutes on Windows, macOS, Linux or WSL.
        </p>
        <div class="fe-install">
<pre><code>git clone https://github.com/jjcremmers/PyFEM.git
cd PyFEM
python -m pip install .
pyfem examples/ch04/ShallowtrussRiks.pro</code></pre>
        </div>
        <p class="fe-scroll-text">
          Every release has its own manual that matches the code of that version. Start with the
          <a href="/PyFEM/latest/installation/installation.html">installation guide</a> and the
          <a href="/PyFEM/latest/introduction/quickstart.html">quickstart</a>, then work through the
          <a href="/PyFEM/latest/tutorials/overview.html">tutorials</a>.
        </p>
        <p class="fe-scroll-text fe-note">
          <strong>Using PyFEM in your work?</strong> Please cite the textbook and the software
          (<a href="https://github.com/jjcremmers/PyFEM/blob/main/CITATION.cff">CITATION.cff</a>):
          J.J.C. Remmers, <em>PyFEM: A Python Finite Element Code</em>, version 2026.12,
          github.com/jjcremmers/PyFEM.
        </p>
      </div>

      <div class="fe-scroll-image-card fe-versions">
        <div class="fe-tag">Versions &amp; documentation</div>

        <div class="fe-version fe-version-latest">
          <div class="fe-version-head">
            <h3>Latest</h3>
            <span class="fe-pill fe-pill-blue">main branch</span>
          </div>
          <p>The newest code. The manual is rebuilt on every change.</p>
          <p class="fe-version-links">
            <a href="/PyFEM/latest/">Manual</a> ·
            <a href="https://github.com/jjcremmers/PyFEM/tree/main">Browse code</a>
          </p>
        </div>

        <div class="fe-version">
          <div class="fe-version-head">
            <h3>2026.12</h3>
            <span class="fe-pill fe-pill-green">current release</span>
          </div>
          <p>Stable release of December 2026 (Python 3.9 – 3.14).</p>
          <p class="fe-version-links">
            <a href="/PyFEM/2026.12/">Manual</a> ·
            <a href="https://github.com/jjcremmers/PyFEM/releases/tag/2026.12">Release notes</a> ·
            <a href="https://github.com/jjcremmers/PyFEM/archive/refs/tags/2026.12.zip">Download (zip)</a>
          </p>
        </div>

        <div class="fe-version">
          <div class="fe-version-head">
            <h3>1.0</h3>
            <span class="fe-pill fe-pill-yellow">book edition, 2012</span>
          </div>
          <p>The original version, as published with the book, kept unchanged for reference.</p>
          <p class="fe-version-links">
            <a href="https://github.com/jjcremmers/PyFEM/tree/main/v1">Code &amp; PDF manual</a> ·
            <a href="https://www.wiley.com/legacy/wileychi/deborst/material.html">Wiley companion site</a>
          </p>
        </div>

        <p class="fe-caption">
          All versions and manuals are listed at
          <a href="/pyfem/versions/">jorisremmers.com/pyfem/versions</a>.
        </p>
      </div>
    </div>
  </section>

  <!-- CTA STRIP ----------------------------------------------------------- -->
  <section class="fe-cta-strip">
    <div class="container">
      <img class="fe-cta-logo" src="/assets/img/pyfem/pyfem_logo.png" alt="PyFEM">
      <h2>Teach, learn and explore non-linear finite elements</h2>
      <p>
        Clone the repository, run the examples from the book, and adapt the code to your own
        course or research project. Questions, bug reports and contributions are welcome.
      </p>
      <div class="fe-cta-buttons">
        <a href="/PyFEM/latest/" class="btn fe-cta-btn-secondary">📖 Documentation</a>
        <a href="https://github.com/jjcremmers/PyFEM" class="btn fe-cta-btn-secondary">💻 View on GitHub</a>
        <a href="https://www.wiley.com/en-us/Nonlinear+Finite+Element+Analysis+of+Solids+and+Structures%2C+2nd+Edition-p-9780470666449" class="btn fe-cta-btn-secondary">📘 The textbook</a>
        <a href="/courses/4mm00" class="btn fe-cta-btn-secondary">🎓 Example course</a>
        <a href="https://github.com/jjcremmers/PyFEM/discussions" class="btn fe-cta-btn-secondary">💬 Discussions</a>
        <a href="mailto:j.j.c.remmers@tue.nl?subject=Information%20on%20PyFEM" class="btn fe-cta-btn-secondary">✉️ Get in touch</a>
      </div>
    </div>
  </section>

</div>

<style>
/* Root wrapper */
.fe-showcase {
  font-family: inherit;
  font-size: 1rem;
  --showcase-offwhite: #f3f0e9;
  --showcase-navy: #071b2b;
  --pyfem-blue: #0a86f0;
  --pyfem-cyan: #00a3d9;
  --pyfem-green: #3daa35;
  --pyfem-yellow: #ffc81e;
  color: var(--global-text-color, #111);
}

/* ---------------- HERO ---------------- */

.fe-hero {
  position: relative;
  min-height: 90vh;
  display: flex;
  align-items: center;
  overflow: hidden;
  background: var(--showcase-navy);
  color: #ffffff !important;
}

.fe-hero-media {
  position: absolute;
  inset: 0;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  transform: none;
  filter: none;
}

.fe-hero-overlay {
  display: none;
}

.fe-hero-content {
  position: relative;
  z-index: 1;
  max-width: 760px;
  padding: 5rem 1.5rem;
}

.fe-hero-logo {
  width: min(260px, 60vw);
  height: auto;
  display: block;
  margin-bottom: 1.6rem;
}

.fe-eyebrow {
  text-transform: uppercase;
  letter-spacing: 0.18em;
  font-size: 0.8rem;
  opacity: 0.8;
  margin-bottom: 0.5rem;
}

.fe-hero h1 {
  font-size: clamp(2.3rem, 4.4vw, 3.4rem);
  line-height: 1.08;
  margin-bottom: 1.5rem;
  max-width: 34rem;
}

.fe-hero-text {
  font-size: 1.02rem;
  max-width: 34rem;
  opacity: 0.9;
}

.fe-hero-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  margin-top: 1.8rem;
}

.fe-hero-actions .btn {
  border-radius: 999px;
  padding: 0.6rem 1.4rem;
  font-weight: 600;
  text-transform: none;
  box-shadow: none;
}

.fe-showcase .fe-hero .fe-btn-primary {
  background: var(--pyfem-blue);
  border: 1px solid var(--pyfem-blue);
  color: #ffffff !important;
}

.fe-showcase .fe-hero .fe-btn-primary:hover {
  background: #0670cc;
}

.fe-btn-ghost {
  background: rgba(255, 255, 255, 0.55);
  border: 1px solid rgba(7, 27, 43, 0.35);
}

.fe-hero-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem;
  margin-top: 1.6rem;
}

.fe-hero-badges span {
  border-radius: 999px;
  padding: 0.4rem 0.9rem;
  font-size: 0.85rem;
  background: rgba(250, 250, 252, 0.55);
  backdrop-filter: blur(18px);
  border: 1px solid rgba(7, 27, 43, 0.15);
}

/* ---------------- SCROLL SECTIONS ---------------- */

.fe-scroll-section {
  position: relative;
  min-height: 100vh;
  display: flex;
  align-items: stretch;
  padding: 6rem 0;
  background: var(--showcase-offwhite);
}

.fe-scroll-section.fe-alt {
  background: var(--showcase-navy);
  color: #f5f5f7;
}

.fe-scroll-inner {
  display: grid;
  grid-template-columns: minmax(0, 1.1fr) minmax(0, 1.25fr);
  gap: 3rem;
}

.fe-scroll-sticky {
  position: sticky;
  top: 96px; /* approx. below nav bar */
  align-self: flex-start;
}

.fe-scroll-section h2 {
  font-size: clamp(2.2rem, 3vw, 2.6rem);
  line-height: 1.1;
  margin: 0.4rem 0 1.2rem;
}

.fe-scroll-text {
  font-size: 1rem;
  max-width: 34rem;
}

.fe-note {
  border-left: 3px solid var(--pyfem-green);
  padding-left: 0.9rem;
  font-size: 0.95rem;
}

.fe-keypoints {
  list-style: none;
  padding: 0;
  margin-top: 1.5rem;
  max-width: 34rem;
}

.fe-keypoints li {
  position: relative;
  padding-left: 1.4rem;
  margin-bottom: 0.6rem;
  font-size: 0.96rem;
}

.fe-keypoints li::before {
  content: "●";
  position: absolute;
  left: 0;
  top: 0.1rem;
  font-size: 0.6rem;
  color: var(--pyfem-blue);
}

.fe-keypoints li:nth-child(4n+2)::before { color: var(--pyfem-green); }
.fe-keypoints li:nth-child(4n+3)::before { color: var(--pyfem-yellow); }
.fe-keypoints li:nth-child(4n+4)::before { color: var(--pyfem-cyan); }

.fe-showcase a {
  text-decoration: none;
  border-bottom: 1px solid currentColor;
  border-bottom-color: rgba(10, 134, 240, 0.35);
}

.fe-showcase a.btn,
.fe-showcase .fe-scroll-image-card > a {
  border-bottom: none;
}

.fe-showcase code {
  font-size: 0.86em;
  padding: 0.1em 0.35em;
  border-radius: 4px;
  background: rgba(7, 27, 43, 0.08);
  color: inherit;
}

.fe-alt code {
  background: rgba(255, 255, 255, 0.12);
}

.fe-install pre {
  max-width: 34rem;
  margin: 1.2rem 0 1.4rem;
  padding: 1rem 1.2rem;
  border-radius: 0.9rem;
  background: var(--showcase-navy);
  border: 1px solid rgba(148, 163, 184, 0.35);
  overflow-x: auto;
}

.fe-install pre code {
  background: none;
  padding: 0;
  color: #e6edf3 !important;
  font-size: 0.86rem;
  line-height: 1.6;
}

/* ---------------- IMAGE CARDS ---------------- */

.fe-scroll-image-card {
  align-self: start;
  font-family: inherit;
  font-size: 1rem;
  background: rgba(251, 250, 246, 0.96);
  border-radius: 1.5rem;
  padding: 1.25rem 1.25rem 1.4rem;
  box-shadow: 0 24px 60px rgba(15, 23, 42, 0.22);
  border: 1px solid rgba(148, 163, 184, 0.35);
  backdrop-filter: blur(18px);
  transform-origin: center;
  transform: translateY(0) scale(1);
  transition: transform 350ms ease, box-shadow 350ms ease;
}

.fe-alt .fe-scroll-image-card {
  background: radial-gradient(circle at 0 0, rgba(96, 165, 250, 0.15), transparent),
              rgba(15, 23, 42, 0.95);
  border: 1px solid rgba(148, 163, 184, 0.45);
}

.fe-alt .fe-scroll-image-card,
.fe-alt .fe-scroll-image-card * {
  color: #ffffff !important;
  font-family: inherit;
}

.fe-scroll-image-card:hover {
  transform: translateY(-6px) scale(1.01);
  box-shadow: 0 32px 80px rgba(15, 23, 42, 0.32);
}

.fe-scroll-image-card img {
  width: 100%;
  display: block;
  border-radius: 1rem;
  margin-bottom: 0.85rem;
}

.fe-tag {
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  opacity: 0.75;
  margin-bottom: 0.6rem;
}

.fe-caption {
  font-size: 0.9rem;
  opacity: 0.8;
  margin-bottom: 0;
}

/* ---------------- VERSION CARDS ---------------- */

.fe-version {
  background: #ffffff;
  border: 1px solid rgba(148, 163, 184, 0.4);
  border-radius: 1rem;
  padding: 1rem 1.15rem 0.85rem;
  margin-bottom: 0.9rem;
}

.fe-version-latest {
  border-left: 4px solid var(--pyfem-blue);
}

.fe-version-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.8rem;
  margin-bottom: 0.35rem;
}

.fe-version h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin: 0;
}

.fe-version p {
  margin-bottom: 0.35rem;
  font-size: 0.93rem;
}

.fe-version-links {
  font-weight: 600;
}

.fe-pill {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  border-radius: 999px;
  padding: 0.2rem 0.65rem;
  white-space: nowrap;
}

.fe-pill-blue   { background: rgba(10, 134, 240, 0.14); color: #075fae; }
.fe-pill-green  { background: rgba(61, 170, 53, 0.16);  color: #2a7a24; }
.fe-pill-yellow { background: rgba(255, 200, 30, 0.28); color: #7a5a00; }

/* ---------------- CTA STRIP ---------------- */

.fe-cta-strip {
  padding: 4.5rem 0 5rem;
  text-align: center;
  background: radial-gradient(circle at 10% 0, rgba(59, 130, 246, 0.12), transparent),
              radial-gradient(circle at 90% 100%, rgba(236, 72, 153, 0.16), transparent),
              var(--showcase-offwhite);
}

.fe-cta-logo {
  width: 170px;
  height: auto;
  margin: 0 auto 1.6rem;
  display: block;
}

.fe-cta-strip h2 {
  font-size: clamp(2rem, 3vw, 2.5rem);
  margin-bottom: 0.9rem;
}

.fe-cta-strip p {
  max-width: 38rem;
  margin: 0 auto 2rem;
  font-size: 1rem;
  opacity: 0.9;
}

.fe-cta-buttons {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 0.9rem;
  max-width: 52rem;
  margin: 0 auto;
}

.fe-cta-btn {
  padding-inline: 1.8rem;
  padding-block: 0.7rem;
  border-radius: 999px;
  font-weight: 500;
}

.fe-cta-btn-secondary {
  border-radius: 999px;
  border: 1px solid rgba(148, 163, 184, 0.8);
  background: rgba(255, 255, 255, 0.6);
}

/* ---------------- RESPONSIVE ---------------- */

@media (max-width: 991px) {
  .fe-hero {
    min-height: 80vh;
  }

  .fe-scroll-inner {
    grid-template-columns: minmax(0, 1fr);
  }

  .fe-scroll-sticky {
    position: static;
  }

  .fe-scroll-image-card {
    margin-top: 2rem;
  }
}

@media (max-width: 576px) {
  .fe-hero-content {
    padding-top: 4rem;
    padding-bottom: 4rem;
  }

  .fe-hero h1 {
    font-size: 2.1rem;
  }
}

/* Force full-width “Apple style” sections */
.fe-hero,
.fe-scroll-section {
  width: 100vw;
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
}

.fe-hero-media {
  background-size: cover;
  background-position: center center;
  background-repeat: no-repeat;
}

.fe-scroll-section .fe-scroll-image {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

/* Final CTA background using same hero image */
.fe-cta-strip {
  width: 100vw;
  position: relative;
  left: 50%;
  right: 50%;
  margin-left: -50vw;
  margin-right: -50vw;
  padding: 6rem 0 7rem;

  background-image: url('/assets/img/pyfem/pyfem_background.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.fe-cta-strip,
.fe-cta-strip * {
  color: #000000 !important;
}

/* Dark text on light sections (independent of the site's dark mode) */
.fe-scroll-section:not(.fe-alt),
.fe-scroll-section:not(.fe-alt) h2,
.fe-scroll-section:not(.fe-alt) h3,
.fe-scroll-section:not(.fe-alt) p,
.fe-scroll-section:not(.fe-alt) li,
.fe-scroll-section:not(.fe-alt) .fe-eyebrow {
  color: #001322;
}

.fe-scroll-section:not(.fe-alt) a:not(.btn) {
  color: #075fae;
}

/* White text on dark sections */
.fe-alt,
.fe-alt h1,
.fe-alt h2,
.fe-alt h3,
.fe-alt p,
.fe-alt ul,
.fe-alt li,
.fe-alt .fe-eyebrow,
.fe-alt .fe-caption,
.fe-alt .fe-keypoints li {
  color: #ffffff !important;
}

.fe-alt a:not(.btn) {
  color: #7cc4ff !important;
  border-bottom-color: rgba(124, 196, 255, 0.4);
}

/* Dark text in the light hero section */
.fe-hero,
.fe-hero * {
  color: #001322 !important;
  --global-text-color: #001322 !important;
}

.fe-hero .fe-btn-primary {
  color: #ffffff !important;
}
</style>
