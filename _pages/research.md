---
layout: default
title: research
permalink: /research/
nav: true
nav_order: 1
---

<div class="post">
  <header class="post-header">
    <h1 class="post-title">Research</h1>
    <p class="post-description"></p>
  </header>

  <article>
    <style>.post-title{font-size:2rem}</style>

    <div class="research-intro">
      <div class="research-header">
        <div class="research-text">
          <p>
            My research goal is to build <strong>an interpretable, biologically-grounded deep learning model that understands how different cell states respond to perturbation, and how they interact with each other within tumor micro environment. This will ultimately enable therapeutic discovery</strong>. In this idea, my current research focuses on <strong>single-cell perturbation modeling</strong>. Starting with cancer target drug discovery and its target activity prediction, I was motivated to discover the perturbation response in a cellular system level.
          </p>
        </div>
        <div class="research-figure">
          <img src="{{ '/assets/img/central-dogma.png' | relative_url }}" alt="Research overview">
        </div>
      </div>
    </div>

    <!-- Research Interest 1 (linked from the about page as /research/#interest-1) -->
    <div class="research-area" id="interest-1">
      <h3>Single-cell perturbation modeling via graph diffusion</h3>
      <div class="research-header">
        <div class="research-figure research-figure--small" style="flex: 0 0 50%; max-width: 50%;">
          <img src="{{ '/assets/img/research-graph-diffusion.png' | relative_url }}" alt="Research Interest 1 figure">
        </div>
        <div class="research-text">
          <p>
            Perturbation modeling is important because it enables prediction of how cell states respond to perturbations, especially when those are considered out of distribution. Peturbation essentially induces change in gene-gene interaction. With graph diffusion, I aim to model how this gene-gene interaction changes given certain cell states and perturbation conditions. The model will quantify the distance (i.e. delta) between cell states, ultimately discovering the perturbation-induced cell trajectory. Questions I am interested in include: 
             <!-- Placeholder description of this research area: the problem, why it matters, and the approach. Related work can be cited inline [<a href="#">P1</a>]. Questions I am interested in include: -->
          </p>
          <ul>
            <li><em>How can we design an interpretable model that rewires perturbation-induced change in gene-gene interactions?</em></li>
            <li><em>How can we measure the distance between cell states?</em></li>
          </ul>
        </div>
      </div>

      <h4>Pilot Study</h4>
      <div class="publications">
        <ol class="bibliography">
          <li>
            <div class="links">
              <a href="{{ '/assets/pdf/website.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>
            </div>
          </li>
        </ol>
      </div>
    </div>

    <!-- Research Interest 2 (linked from the about page as /research/#interest-2) -->
    <div class="research-area" id="interest-2">
      <h3>Peptide-guided small molecule PPI inhibitor generation</h3>
      <div class="research-header">
        <div class="research-figure research-figure--small" style="flex: 0 0 50%; max-width: 50%;">
          <img src="{{ '/assets/img/pift.png' | relative_url }}" alt="Research Interest 2 figure">
        </div>
        <div class="research-text">
          <p>
            Peptides and small molecules are structurally heterogeneous. How can we represent the two binders' interaction pattern with the target protein, and guide the pretrained generative model, using peptide-target as a reference? I proposed a pharmacophore-based, target-conditioned interface encoder that aligns peptides and small molecules in a shared representation space. Then, the embedding distances serve as an objective for joint guidance of discrete diffusion and flow matching. Empirically, our model generated molecules that better recover peptide–target interactions and outperforms docking scores than general structure-based, hotspot-based pharmacophore conditioning, and atom-level peptide-mimicry baselines [<a href="https://arxiv.org/abs/2610.41322" target="_blank" rel="noopener">P2</a>]. The main questions were:
          </p>
          <ul>
            <li><em>How can we align the two modalities in a shared representation space? What is the shared feature between them?</em></li>
            <li><em>How can we guide a discrete graph diffusion model with a non-differentiable objective?</em></li>
          </ul>
        </div>
      </div>

      <h4>Publications</h4>
      <div class="publications">
        <ol class="bibliography">
          <li>
            <div class="row">
              <div class="col-sm-2 abbr"><div class="badge-stack"><abbr class="badge">Preprint</abbr></div></div>
              <div class="col-sm-8">
                <div class="title">Transferring Peptide-Target Interaction Patterns to Small Molecules by Joint Guidance for Diffusion and Flow Matching</div>
                <div class="author"><em>Jian Lee</em>, Changyun Cho, and Sun Kim</div>
                <div class="periodical"><em class="journal">arXiv:2610.41322</em>, 2026</div>
                <div class="links">
                  <a href="https://arxiv.org/abs/2610.41322" class="btn btn-sm z-depth-0" role="button" rel="external nofollow noopener" target="_blank">arXiv</a>
                </div>
              </div>
            </div>
          </li>
        </ol>
      </div>
    </div>

    <!-- Research Interest 3 (linked from the about page as /research/#interest-3) -->
    <div class="research-area" id="interest-3">
      <h3>Assay-based prediction of target/off-target selectivity of small molecules</h3>
      <div class="research-header">
        <div class="research-figure research-figure--small" style="flex: 0 0 50%; max-width: 50%;">
          <img src="{{ '/assets/img/target-off-target-model.png' | relative_url }}" alt="Research Interest 3 figure">
        </div>
        <div class="research-text">
          <p>
            While structure-based virtual screening approaches leveraging tools like AlphaFold are widely used, they are often computationally expensive at scale, and their predictions remain subject to error. Assay data provides biologically grounded evidence for predicting target selectivity, accounting for off-target effects. Learning the subgraph patterns of active/inactive molecules would enable accruate prediction. With this hypothesis, I conducted a pilot study of predicting target activity based on subgraph mining using assay data, and co-developed this into a full study. The underlying core question was:
          </p>
          <ul class="no-clear">
            <li><em>How can we predict the target selectivity of unseen drugs with assay data?</em></li>
          </ul>
        </div>
      </div>

      <h4>Selected Papers</h4>
      <div class="publications">
        <ol class="bibliography">
          <li>
            <div class="row">
              <div class="col-sm-2 abbr"><div class="badge-stack"><abbr class="badge">Preprint</abbr></div></div>
              <div class="col-sm-8">
                <div class="title">Novel Assay-Based Virtual Screening for Target vs Off-Target Selectivity via Subgraph Mining</div>
                <div class="author">Youngkuk Kim*, <em>Jian Lee</em>*, Daeun Kong, Jinha Yu, and Sun Kim</div>
                <div class="periodical">*Equal contribution, 2026</div>
                <div class="links">
                  <span class="request-only">
                    <input type="checkbox" id="req-selectivity" class="request-toggle">
                    <label for="req-selectivity" class="btn btn-sm z-depth-0">PDF</label>
                    <span class="request-note">Manuscript provided upon request</span>
                  </span>
                </div>
              </div>
            </div>
          </li>
        </ol>
      </div>
    </div>

    <h2 class="research-group">Past Research</h2>

    <!-- Research Interest 4 (linked from the about page as /research/#interest-4) -->
    <div class="research-area" id="interest-4">
      <h3>Cumpa: Counselor-authored AI agent for mental health</h3>
      <p class="research-affiliation">@ <a href="https://ic.kaist.ac.kr" target="_blank" rel="noopener">IC Lab</a>, KAIST</p>
      <div class="research-header">
        <div class="research-figure research-figure--small" style="flex: 0 0 50%; max-width: 50%;">
          <img src="{{ '/assets/img/cumpa.png' | relative_url }}" alt="Research Interest 4 figure">
        </div>
        <div class="research-text">
          <p>
            For young adults dealing with everyday stress and anxiety, providing micro-interventions in a regular basis is important. I developed Cumpa into a customizable AI agent that enables counseling professionals to directly define its behavior and design counseling flows without programming expertise. The underlying core question was:
          </p>
          <ul class="no-clear">
            <li><em>How can counselors without programming experience intuitively design and customize an AI agent's behavior for different client profiles?</em></li>
            <li><em>How can counseling knowledge from a broad micro-intervention literature be translated into reusable components for an AI agent?</em></li>
          </ul>
        </div>
      </div>

      <h4>Source Code</h4>
      <div class="publications">
        <ol class="bibliography">
          <li>
            <div class="links">
              <a href="https://github.com/GianniLee/Cumpa" class="btn btn-sm z-depth-0" role="button" rel="external nofollow noopener" target="_blank">GitHub</a>
            </div>
          </li>
        </ol>
      </div>
    </div>
  </article>
</div>
