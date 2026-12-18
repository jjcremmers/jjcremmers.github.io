---
layout: page
title: PyFEM documentation
permalink: /pyfem/versions/
nav: false
description: All versions of PyFEM and their manuals.
---

<!--
  The list of versions (with the address of each PDF manual, a file of a
  GitHub release of PyFEM) comes from /PyFEM/versions.json, which the PyFEM
  workflow publish-docs rewrites on every push to main and every release
  (tools/publish_docs.sh in the PyFEM repository). The manuals themselves are
  served from the gh-pages branch of PyFEM, under /PyFEM/latest/ and
  /PyFEM/<version>/. Only the book edition (1.0) is fixed in this page.
-->

<div class="pv">
<p>PyFEM is an open-source finite element code in Python for teaching, research and prototyping in computational solid mechanics. Each manual covers installation, the input files, every element, material, solver and output module, and how each of them is implemented. The source code is on GitHub at <a href="https://github.com/jjcremmers/PyFEM">github.com/jjcremmers/PyFEM</a>.</p>
<h2>Latest version</h2>
<div id="pv-latest"><p class="pv-muted">Loading the list of versions&hellip;</p></div>
<h2>Releases</h2>
<p class="pv-muted">Each release keeps its own manual, matching the code of its tag.</p>
<div id="pv-releases"></div>
<div class="pv-card">
<div class="pv-head"><h3>1.0</h3><span class="pv-pill pv-pill-yellow">book edition, 2012</span></div>
<p>The original version, as published with the book, kept unchanged for reference.</p>
<p class="pv-links"><a href="https://github.com/jjcremmers/PyFEM/tree/main/v1">Code &amp; PDF manual</a> &middot; <a href="https://www.wiley.com/legacy/wileychi/deborst/material.html">Wiley companion site</a></p>
</div>
<h2>About the book</h2>
<div class="pv-card pv-book">
<img src="/PyFEM/latest/_images/cover.jpg" alt="Cover of Non-Linear Finite Element Analysis of Solids and Structures" onerror="this.style.display='none'">
<div>
<p>PyFEM accompanies the textbook</p>
<p><strong><a href="https://www.wiley.com/en-us/Nonlinear+Finite+Element+Analysis+of+Solids+and+Structures%2C+2nd+Edition-p-9780470666449">Non-Linear Finite Element Analysis of Solids and Structures</a></strong><br>
R. de Borst, M.A. Crisfield, J.J.C. Remmers and C.V. Verhoosel<br>
John Wiley &amp; Sons, 2nd edition, 2012 &middot; ISBN 978-0-470-66644-9</p>
<p class="pv-muted">The book gives the theory; PyFEM implements its methods and examples.</p>
</div>
</div>
<p class="pv-muted pv-foot">More about PyFEM on the <a href="/pyfem/">PyFEM page</a>.<span id="pv-updated"></span></p>
</div>

<script>
(function () {
  var BASE = "/PyFEM/";
  var REPO = "https://github.com/jjcremmers/PyFEM";

  function esc(text) {
    return String(text == null ? "" : text)
      .replace(/&/g, "&amp;").replace(/</g, "&lt;").replace(/>/g, "&gt;")
      .replace(/"/g, "&quot;").replace(/'/g, "&#39;");
  }

  // 2026.12 and 2026.12.1 -> "December 2026"
  function month(version) {
    var p = String(version).split(".");
    var d = new Date(Date.UTC(+p[0], +p[1] - 1, 1));
    if (isNaN(d.getTime())) return "";
    return d.toLocaleString("en-GB", { month: "long", year: "numeric", timeZone: "UTC" });
  }

  // " · PDF" when versions.json lists a PDF for this manual.
  function pdfLink(v) {
    return v.pdf ? ' &middot; <a href="' + esc(v.pdf) + '">PDF</a>' : "";
  }

  function clone(ref) {
    return '<pre class="pv-clone"><code>git clone ' + (ref ? "-b " + esc(ref) + " " : "") +
           REPO + '.git</code></pre>';
  }

  function latestCard(l) {
    var html = '<div class="pv-card pv-latest">' +
      '<div class="pv-head"><h3>Latest</h3><span class="pv-pill pv-pill-blue">main branch</span></div>' +
      "<p>The newest code. The manual is rebuilt on every change.</p>";
    if (l.commit) {
      html += '<p class="pv-muted">Commit <a href="' + REPO + "/commit/" + esc(l.commit) + '"><code>' +
              esc(l.commit) + "</code></a>" + (l.date ? ", " + esc(l.date) : "") + ".</p>";
    }
    html += '<p class="pv-links"><a href="' + BASE + esc(l.path || "latest/") + '">Manual</a>' + pdfLink(l) +
            ' &middot; <a href="' + REPO + '/tree/main">Browse code</a></p>' + clone("") + "</div>";
    return html;
  }

  function releaseCard(r, current) {
    var m = month(r.version);
    return '<div class="pv-card">' +
      '<div class="pv-head"><h3>' + esc(r.version) + "</h3>" +
      (current ? '<span class="pv-pill pv-pill-green">current release</span>'
               : '<span class="pv-pill pv-pill-grey">previous release</span>') + "</div>" +
      "<p>Stable release" + (m ? " of " + esc(m) : "") +
      (r.date ? ' <span class="pv-muted">(published ' + esc(r.date) + ")</span>" : "") + ".</p>" +
      '<p class="pv-links"><a href="' + BASE + esc(r.path || r.version + "/") + '">Manual</a>' + pdfLink(r) +
      ' &middot; <a href="' + REPO + "/releases/tag/" + esc(r.version) + '">Release notes</a> &middot; ' +
      '<a href="' + REPO + "/archive/refs/tags/" + esc(r.version) + '.zip">Download (zip)</a></p>' +
      clone(r.version) + "</div>";
  }

  fetch(BASE + "versions.json", { cache: "no-cache" })
    .then(function (response) {
      if (!response.ok) throw new Error(response.status);
      return response.json();
    })
    .then(function (data) {
      document.getElementById("pv-latest").innerHTML = latestCard(data.latest || {});
      var releases = data.releases || [];
      document.getElementById("pv-releases").innerHTML = releases.length
        ? releases.map(function (r, i) { return releaseCard(r, i === 0); }).join("")
        : '<p class="pv-muted">No releases yet.</p>';
      if (data.updated) {
        document.getElementById("pv-updated").textContent = " List updated " + data.updated + ".";
      }
    })
    .catch(function () {
      document.getElementById("pv-latest").innerHTML =
        '<p class="pv-muted">The list of versions could not be loaded. The manual of the newest code is at ' +
        '<a href="' + BASE + 'latest/">' + BASE + "latest/</a>.</p>";
    });
})();
</script>

<style>
.pv { max-width: 46rem; }
.pv h2 { font-size: 1.3rem; margin-top: 2rem; padding-bottom: .3rem;
         border-bottom: 1px solid var(--global-divider-color, #ddd); }
.pv h3 { font-size: 1.15rem; margin: 0; }
.pv-card { border: 1px solid var(--global-divider-color, rgba(148, 163, 184, .4));
           border-radius: 1rem; padding: 1rem 1.15rem .85rem; margin: 1rem 0;
           background: var(--global-card-bg-color, transparent); }
.pv-card p { margin: .3rem 0; }
.pv-latest { border-left: 4px solid #0a86f0; }
.pv-head { display: flex; justify-content: space-between; align-items: center;
           gap: .8rem; margin-bottom: .35rem; }
.pv-links { font-weight: 600; }
.pv-muted { opacity: .75; font-size: .92rem; }
.pv-pill { font-size: .72rem; text-transform: uppercase; letter-spacing: .1em;
           border-radius: 999px; padding: .2rem .65rem; white-space: nowrap; }
.pv-pill-blue   { background: rgba(10, 134, 240, .14); color: #075fae; }
.pv-pill-green  { background: rgba(61, 170, 53, .16);  color: #2a7a24; }
.pv-pill-yellow { background: rgba(255, 200, 30, .28); color: #7a5a00; }
.pv-pill-grey   { background: rgba(127, 127, 127, .15); color: inherit; opacity: .85; }
.pv-clone { margin: .5rem 0 .2rem; padding: .5rem .7rem; border-radius: .4rem;
            background: var(--global-code-bg-color, rgba(127, 127, 127, .1)); overflow-x: auto; }
.pv-clone code { user-select: all; font-size: .85rem; background: none; }
.pv-book { display: flex; gap: 1rem; align-items: flex-start; }
.pv-book img { width: 90px; height: auto; border-radius: 2px; box-shadow: 1px 1px 5px rgba(0, 0, 0, .25); }
.pv-foot { margin-top: 1.5rem; }
</style>
