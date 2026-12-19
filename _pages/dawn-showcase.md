---
layout: page
title: ""
permalink: /dawn/
nav: false          # if you want it in the menu, depends on your nav setup
description: Dawn, a C++ finite element code for non-linear and multi-physics solid mechanics, additive manufacturing process simulation and parallel computing.
---

<div class="fe-showcase">

  <!-- HERO SECTION -------------------------------------------------------- -->
  <section class="fe-hero">
    <div class="fe-hero-media"
         style="background-image: url('/assets/img/dawn/dawn_background.png');">
    </div>

    <div class="fe-hero-overlay"></div>

    <div class="fe-hero-content container">
      <img class="fe-hero-logo" src="/assets/img/dawn/dawn_logo_white.png" alt="Dawn">
      <p class="fe-eyebrow">Finite element computing in C++</p>
      <h1 style="font-weight: 700;">Non-linear and multi-physics simulation, from laptop to cluster.</h1>
      <p class="fe-hero-text">
        Dawn is a finite and discrete element code for research and education in computational
        mechanics. It combines a large library of elements, material models and solvers with
        process models for additive manufacturing, and runs in parallel with MPI.
      </p>
      <p class="fe-hero-text">
        Dawn grew out of two decades of research at Eindhoven University of Technology and is
        built on the Jem/Jive libraries by Dynaflow. Ready-to-run releases for Linux and Windows
        (WSL) are available free of charge.
      </p>
      <div class="fe-hero-actions">
        <a href="/dawn/latest/" class="btn fe-btn-primary">📖 Read the manual</a>
        <a href="#versions" class="btn fe-btn-ghost">⬇️ Get Dawn</a>
      </div>
      <div class="fe-hero-badges">
        <span>⚙️ Non-linear &amp; multi-physics</span>
        <span>🖨️ Additive manufacturing</span>
        <span>🖥️ MPI parallel</span>
        <span>🧩 Modular C++</span>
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
          Dawn covers linear and non-linear analysis in 2D, axisymmetric and 3D settings, from small
          strains to finite deformations. Every formulation is a self-contained C++ class, and the
          input file selects it by name, so the same code serves both standard engineering problems
          and new research models.
        </p>
        <ul class="fe-keypoints">
          <li><a href="/dawn/latest/models/overview.html"><strong>30+ element models</strong></a>: small- and finite-strain
              continua, beams, rods, Reissner–Mindlin and solid-like shells, interface and cohesive-zone
              elements, contact, porous media, gradient and phase-field models, and SPH particles.</li>
          <li><a href="/dawn/latest/materials/overview.html"><strong>50+ material models</strong></a>: elasticity
              (isotropic to fully anisotropic, hyperelastic), plasticity, damage, more than twenty
              cohesive laws, composite failure criteria, visco-elasticity and phase-change models.
              Abaqus and LS-DYNA user materials can also be linked in.</li>
          <li><a href="/dawn/latest/modules/index.html"><strong>Solvers</strong></a>: linear, Newton–Raphson, explicit
              dynamics, Riks and Ramm arc-length, staggered, and dissipation-based path following.</li>
          <li><a href="/dawn/latest/modules/index.html"><strong>Output</strong></a>: VTK for ParaView, HDF5, Gnuplot,
              Nutils and particle writers, plus restart files.</li>
        </ul>
      </div>
      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Pinched hemisphere</div>
        <img src="/assets/img/dawn/dawn_shell.jpg"
             alt="Large deformation of a pinched hemisphere computed with solid-like shell elements in Dawn">
        <p class="fe-caption">
          A classic shell benchmark under large deformation: a hemisphere with an 18° hole, pinched
          at its equator and modelled with solid-like shell elements. One quarter is computed and
          mirrored for display.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 2: MULTI-PHYSICS & ADDITIVE MANUFACTURING ------------------- -->
  <section class="fe-scroll-section fe-alt">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Multi-physics coupling</p>
        <h2>Thermal, mechanical,<br>and beyond, in one model</h2>
        <p class="fe-scroll-text">
          Thermal, hygroscopic and mechanical fields are coupled within one analysis. For additive
          manufacturing, elements are activated during the simulation as material is deposited or
          fused, following the machine path read directly from G-code. The
          <a href="/dawn/latest/tutorial/additive-manufacturing.html">additive manufacturing</a> and
          <a href="/dawn/latest/tutorial/laser-powder-bed-fusion.html">laser powder bed fusion</a>
          tutorials take you through complete process simulations.
        </p>
        <ul class="fe-keypoints">
          <li>Process simulation of fused filament fabrication (FFF), laser powder bed fusion (LPBF)
              and vat photopolymerisation</li>
          <li>Phase-dependent material behaviour for melting and solidification</li>
          <li>Ray-tracing model for the interaction of light with the resin</li>
          <li>Thermo-hygro-mechanical analysis of composite materials</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Fused filament fabrication</div>
        <img src="/assets/img/dawn/dawn_am.jpg"
             alt="Temperature field during fused filament fabrication of a wall, simulated with Dawn">
        <p class="fe-caption">
          A wall printed layer by layer. New elements are switched on along the nozzle path, and
          the fresh material cools as the next layers are added on top.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 3: FRACTURE & DISCRETISATION -------------------------------- -->
  <section class="fe-scroll-section">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Fracture and advanced discretisation</p>
        <h2>Robust solutions <br>beyond the peak load</h2>
        <p class="fe-scroll-text">
          Fracture makes structures snap back: load and displacement both decrease after the peak.
          Dawn's dissipation-based path-following solvers control the energy that cracks dissipate,
          so they can trace these unstable responses from start to finish.
        </p>
        <ul class="fe-keypoints">
          <li>Interface elements with more than twenty cohesive laws, including mixed-mode
              and friction models (see the <a href="/dawn/latest/tutorial/cohesive-zone.html">cohesive-zone tutorial</a>)</li>
          <li>Phase-field fracture and gradient-enhanced damage</li>
          <li>Smoothed particle hydrodynamics (SPH) for large deformations</li>
          <li><a href="/dawn/latest/tutorial/discrete-dislocations.html">Discrete dislocation dynamics</a>
              for plasticity at the micro scale</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Cracking with snap-back</div>
        <img src="/assets/img/dawn/dawn_fracture.png"
             alt="Interface damage in a cracked specimen and the snap-back load-displacement path traced with dissipation control">
        <p class="fe-caption">
          Two cracks grow along interface elements on either side of a hole. Dissipation-based path
          following traces the complete load–displacement response, including both snap-backs.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 4: HPC -------------------------------------------------------- -->
  <section class="fe-scroll-section fe-alt">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">High-performance computing</p>
        <h2>From laptop runs<br>to the cluster</h2>
        <p class="fe-scroll-text">
          Start on your workstation and move to a cluster without changing the model. Domain
          decomposition and MPI are part of Dawn's core, so the input file that runs on a laptop
          also runs on many processes.
        </p>
        <ul class="fe-keypoints">
          <li>MPI-parallel assembly and output, with mesh partitioning and repartitioning</li>
          <li>Batch runs on Slurm clusters, such as the TU/e Umbrella cluster</li>
          <li>Optimised executable with all its libraries included; it needs no compiler</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Example · Domain decomposition</div>
        <img src="/assets/img/dawn/dawn_hpc.jpg"
             alt="The Raasch hook benchmark split over 40 MPI processes in Dawn">
        <p class="fe-caption">
          The Raasch hook benchmark divided over 40 MPI processes. Each colour is the part of the
          mesh that one process assembles and solves.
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
          A compact kernel handles input, meshes, assembly and parallelisation. Element models,
          materials, solvers and output writers are plug-ins that register themselves by name. New
          research ideas are added as new classes, without changes to the rest of the code. This
          makes Dawn well suited to PhD and MSc projects.
        </p>
        <ul class="fe-keypoints">
          <li>A <a href="/dawn/latest/">User Manual</a> for running analyses and a Developer Manual for extending the code</li>
          <li>Templates and registration for new elements, materials, solvers and output modules</li>
          <li>Material test driver to check a constitutive model before using it in a full analysis</li>
          <li>Automated regression tests that compare examples with reference results</li>
        </ul>
      </div>

      <div class="fe-scroll-image-card">
        <div class="fe-tag">Architecture · Kernel and plug-ins</div>
        <img src="/assets/img/dawn/dawn_architecture.png"
             alt="Dawn architecture: a C++ kernel with plug-in models, materials, solvers, process models and output, built on Jem/Jive">
        <p class="fe-caption">
          Dawn's architecture. The kernel and its plug-in modules are built on the Jem/Jive
          libraries for sparse linear algebra, meshes and parallel computing.
        </p>
      </div>
    </div>
  </section>

  <!-- SECTION 6: VERSIONS, DOCUMENTATION & LICENCE ------------------------ -->
  <section class="fe-scroll-section fe-alt" id="versions">
    <div class="fe-scroll-inner container">
      <div class="fe-scroll-sticky">
        <p class="fe-eyebrow">Get Dawn</p>
        <h2>Download, install, <br>read the manual</h2>
        <p class="fe-scroll-text">
          Dawn is distributed as a ready-to-run release for 64-bit Linux, including Windows 10 and 11
          through WSL 2. Everything it needs is included, and it installs in a few minutes (see the
          <a href="/dawn/latest/installation/installation.html">installation guide</a> and the
          <a href="/dawn/latest/user-manual/quickstart.html">quickstart</a>):
        </p>
        <div class="fe-install">
<pre><code>git clone -b latest https://github.com/jjcremmers/dawn.git ~/dawn
cd ~/dawn/examples/installation
../../bin/dawn-opt test.pro</code></pre>
        </div>
        <p class="fe-scroll-text">
          <strong>Free to use.</strong> The release is distributed under the
          <a href="https://github.com/jjcremmers/dawn/blob/latest/LICENSE_RELEASE.md">MIT licence</a>.
          Without a licence key, Dawn runs models up to a limited number of degrees of freedom,
          enough for teaching, the supplied examples and evaluation. A runtime licence key
          unlocks full-size analyses.
          <a href="mailto:j.j.c.remmers@tue.nl?subject=Dawn%20licence%20key">Get in touch</a> to discuss
          the terms or a research collaboration.
        </p>
        <p class="fe-scroll-text fe-note">
          <strong>Using Dawn in your work?</strong> Please cite the software:
          J.J.C. Remmers, <em>Dawn</em>, version 2026.12, github.com/jjcremmers/dawn. Dawn is built on the Jem/Jive libraries developed by Erik Jan Lingen
          (<a href="https://software.dynaflow.com/jive-downloads/">Dynaflow</a>).
        </p>
      </div>

      <div class="fe-scroll-image-card fe-versions">
        <div class="fe-tag">Versions &amp; documentation</div>

        <div class="fe-version fe-version-latest">
          <div class="fe-version-head">
            <h3>Latest</h3>
            <span class="fe-pill fe-pill-blue">newest build</span>
          </div>
          <p>The most recent release. It is replaced by every new build.</p>
          <p class="fe-version-links">
            <a href="/dawn/latest/">Manual</a> ·
            <a href="https://github.com/jjcremmers/dawn/tree/latest">Browse release</a>
          </p>
        </div>

        <div class="fe-version">
          <div class="fe-version-head">
            <h3>2026.12</h3>
            <span class="fe-pill fe-pill-green">current version</span>
          </div>
          <p>Release of December 2026 for Linux x86-64 and Windows (WSL 2).</p>
          <p class="fe-version-links">
            <a href="/dawn/2026.12/">Manual</a> ·
            <a href="https://github.com/jjcremmers/dawn">Release on GitHub</a>
          </p>
        </div>

        <div class="fe-version">
          <div class="fe-version-head">
            <h3>Platforms</h3>
            <span class="fe-pill fe-pill-yellow">supported</span>
          </div>
          <p>Ubuntu 24.04 or any Linux with glibc 2.38 or newer · Windows 10 and 11 with WSL 2 ·
             the TU/e Umbrella cluster. macOS is not supported at the moment.</p>
        </div>

        <p class="fe-caption">
          All versions and their manuals are listed at
          <a href="/dawn/versions/">jorisremmers.com/dawn/versions</a>.
        </p>
      </div>
    </div>
  </section>

  <!-- CTA STRIP ----------------------------------------------------------- -->
  <section class="fe-cta-strip">
    <div class="container">
      <img class="fe-cta-logo" src="/assets/img/dawn/dawn_logo_white.png" alt="Dawn">
      <h2>Ready to see Dawn in action?</h2>
      <p>
        Download the latest release, work through the examples and tutorials, or get in touch to
        discuss licences, collaborations and student projects.
      </p>
      <div class="fe-cta-buttons">
        <a href="/dawn/latest/" class="btn fe-cta-btn-secondary">📖 Documentation</a>
        <a href="https://github.com/jjcremmers/dawn" class="btn fe-cta-btn-secondary">💻 View on GitHub</a>
        <a href="/dawn/versions/" class="btn fe-cta-btn-secondary">🗂️ All versions</a>
        <a href="/projects/" class="btn fe-cta-btn-secondary">🔬 Research projects</a>
        <a href="/pyfem/" class="btn fe-cta-btn-secondary">🐍 PyFEM for teaching</a>
        <a href="mailto:j.j.c.remmers@tue.nl?subject=Information%20on%20Dawn" class="btn fe-cta-btn-secondary">✉️ Get in touch</a>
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
  --showcase-navy: #060b14;
  --brand-blue: #00a8ff;
  --brand-cyan: #36c2b4;
  --brand-green: #3cb43c;
  --brand-yellow: #ffc20e;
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
  background: var(--brand-blue);
  border: 1px solid var(--brand-blue);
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
  border-left: 3px solid var(--brand-green);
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
  color: var(--brand-blue);
}

.fe-keypoints li:nth-child(4n+2)::before { color: var(--brand-green); }
.fe-keypoints li:nth-child(4n+3)::before { color: var(--brand-yellow); }
.fe-keypoints li:nth-child(4n+4)::before { color: var(--brand-cyan); }

.fe-showcase a {
  text-decoration: none;
  border-bottom: 1px solid currentColor;
  border-bottom-color: rgba(0, 168, 255, 0.35);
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
  border-left: 4px solid var(--brand-blue);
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

.fe-pill-blue   { background: rgba(0, 168, 255, 0.14); color: #006aa6; }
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

  background-image: url('/assets/img/dawn/dawn_background.png');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.fe-cta-strip,
.fe-cta-strip * {
  color: #ffffff !important;
}

.fe-cta-btn-secondary {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.45);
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

/* White text in the dark hero section */
.fe-hero,
.fe-hero * {
  color: #ffffff !important;
  --global-text-color: #ffffff !important;
}

.fe-hero .fe-btn-primary {
  color: #ffffff !important;
}

.fe-showcase .fe-hero .fe-btn-ghost {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.45);
}

.fe-hero-badges span {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.22);
}

.fe-showcase .fe-hero .fe-btn-primary:hover {
  background: #0090dd;
}

/* Version cards on the dark section */
.fe-alt .fe-version {
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(148, 163, 184, 0.35);
}

.fe-alt .fe-version-latest {
  border-left: 4px solid var(--brand-blue);
}

.fe-alt .fe-pill-blue   { background: rgba(0, 168, 255, 0.22) !important;  color: #9ad9ff !important; }
.fe-alt .fe-pill-green  { background: rgba(60, 180, 60, 0.25) !important;  color: #a8e6a1 !important; }
.fe-alt .fe-pill-yellow { background: rgba(255, 194, 14, 0.22) !important; color: #ffe08a !important; }

.fe-alt .fe-install pre {
  background: rgba(255, 255, 255, 0.04);
}
</style>
