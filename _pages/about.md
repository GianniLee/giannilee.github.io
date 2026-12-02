---
layout: about
title: about
permalink: /
subtitle: Research Intern, AIGENDRUG<br>B.S. in Computer Science, KAIST (&rsquo;26)

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Seoul, South Korea</p>

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # the contact line at the bottom of this page replaces the social icons

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a prospective PhD student, currently working as a research intern at [AIGENDRUG](https://aigendrug.com) (Jan 2026&ndash;), advised by Professor [Sun Kim](https://scholar.google.com/citations?user=lI_oWS8AAAAJ&hl=en) at Seoul National University. I am interested in spatiotemporal tissue modeling through cells, genes, and their interactions, to enable personalized therapeutic discovery.

After several months of research, I&rsquo;ve written my first paper, [**PIFT: Peptide-Guided Small Molecule Generation via Joint Guidance for Discrete Diffusion and Flow Matching**](https://arxiv.org/abs/2610.41322) (_under review_ at ICLR 2027). 
<!-- This work started from a project on generating small molecules for CP2c, given its known peptide CPTin. -->

My experience in cancer drug and biomarker discovery has led me to a central question: **_how can we predict responses to drug and genetic perturbations while accounting for cellular heterogeneity?_** With this motivation, I am currently working on single-cell perturbation modeling with graph diffusion.

<!-- My long-term goal is to build interpretable models that link single-cell and spatial measurements to the cellular interactions shaping the tumor microenvironment, so that predicted responses come with mechanistic hypotheses that can guide personalized cancer therapy. -->

Before joining AIGENDRUG, I received my B.S. in Computer Science with a minor in Industrial Design from KAIST.

## research

Here, I highlight my research journey. I started off as generative model for structure-based, peptide-guided small molecule design, and extended my interest to target/off-target effect prediction. This threw me an essential question of understanding the biological system to predict how patient respond to perturbations. This had led me to my current research of modeling single-cell perturbation effect.

<h3 class="about-research-group">ongoing</h3>

<div class="publications about-interests">
  <ol class="bibliography">
    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <figure><a href="{{ '/research/#interest-1' | relative_url }}"><img src="{{ '/assets/img/cell-trajectory.png' | relative_url }}" class="preview z-depth-1 rounded" width="100%" height="auto" alt="Research Interest 1"></a></figure>
        </div>
        <div class="col-sm-8">
          <div class="title">
          Single-cell perturbation modeling via graph diffusion</div>
          <div class="periodical"><em>Given cell state and perturbation condition, how can we predict the perturbation-induced cell trajectory?</em></div>
          <div>With graph diffusion, I aim to model latent gene-gene interaction graph, and its change given certain cell states and perturbation conditions. The generation model will quantify the distance (i.e. delta) between cell states, ultimately discovering the perturbation-induced cell trajectory. See <a href="{{ '/research/#interest-1' | relative_url }}">here</a> for more.</div>
          <div class="links">
            <a href="{{ '/assets/pdf/website.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank" rel="noopener">PDF</a>
          </div>
        </div>
      </div>
    </li>
  </ol>
</div>

<h3 class="about-research-group">previous</h3>

<div class="publications about-interests">
  <ol class="bibliography">
    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <figure><a href="{{ '/research/#interest-2' | relative_url }}"><img src="{{ '/assets/img/pift.png' | relative_url }}" class="preview z-depth-1 rounded" width="100%" height="auto" alt="Research Interest 2"></a></figure>
        </div>
        <div class="col-sm-8">
          <div class="title">Peptide-guided PPI inhibitor small molecule generation via joint guidance of discrete diffusion and flow matching</div>
          <div class="periodical"><em>How can we guide model to generate small molecules to using known peptide-target interaction pattern as a reference? How can we tackle the two binders' structural heterogeneity?</em></div>
          <div>See <a href="{{ '/research/#interest-2' | relative_url }}">here</a> for more.</div>
          <div class="links">
            <a href="https://arxiv.org/abs/2610.41322" class="btn btn-sm z-depth-0" role="button" rel="external nofollow noopener" target="_blank">arXiv</a>
          </div>
        </div>
      </div>
    </li>
    <li>
      <div class="row">
        <div class="col col-sm-2 abbr">
          <figure><a href="{{ '/research/#interest-3' | relative_url }}"><img src="{{ '/assets/img/target-off-target.png' | relative_url }}" class="preview z-depth-1 rounded" width="100%" height="auto" alt="Research Interest 3"></a></figure>
        </div>
        <div class="col-sm-8">
          <div class="title">Assay data-based target selectivity prediction of small molecules via subgraph mining</div>
          <div class="periodical"><em>How can we leverage assay data to predict the target selectivity of de-novo small molecules?</em></div>
          <div>See <a href="{{ '/research/#interest-3' | relative_url }}">here</a> for more.</div>
          <div class="links">
            <span class="request-only">
              <input type="checkbox" id="req-selectivity-about" class="request-toggle">
              <label for="req-selectivity-about" class="btn btn-sm z-depth-0">PDF</label>
              <span class="request-note">Manuscript provided upon request</span>
            </span>
          </div>
        </div>
      </div>
    </li>
  </ol>
</div>

## education

<div class="about-edu">
  <div class="about-edu-school">KAIST</div>
  <div class="about-edu-full">Korea Advanced Institute of Science and Technology</div>
  <div class="about-edu-degree">B.S. in Computer Science (&rsquo;26)</div>
</div>

<div class="about-contact">
  Contact: <button type="button" class="copy-email" data-email="jalee0201@gmail.com"><span class="copy-email-label">jalee0201@gmail.com</span><span class="copy-email-hint" aria-hidden="true">copy to clipboard</span></button>, <button type="button" class="copy-email" data-email="jianlee@aigendrug.com"><span class="copy-email-label">jianlee@aigendrug.com</span><span class="copy-email-hint" aria-hidden="true">copy to clipboard</span></button>
</div>

<script>
  document.querySelectorAll(".copy-email").forEach(function (button) {
    function copyFallback(text) {
      var field = document.createElement("textarea");
      field.value = text;
      field.setAttribute("readonly", "");
      field.style.position = "fixed";
      field.style.opacity = "0";
      document.body.appendChild(field);
      field.select();
      try {
        document.execCommand("copy");
      } catch (error) {
        window.location.href = "mailto:" + text;
      }
      document.body.removeChild(field);
    }

    button.addEventListener("click", function () {
      var text = button.dataset.email;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).catch(function () {
          copyFallback(text);
        });
      } else {
        copyFallback(text);
      }
    });
  });
</script>
