---
layout: page
title: Projects
permalink: /projects/
---

<div class="projects-grid">

  <div class="project-card">
    <h3 class="project-title">Risk Regime Dashboard</h3>
    <p class="project-desc">A live macro and risk regime dashboard that classifies the U.S. economy as expansion/contraction and market conditions as risk-on/mixed/risk-off using FRED data. Tracks 12 economic indicators including industrial production, yield curve, S&amp;P 500 trend, credit spreads, and VIX. Auto-updated monthly via GitHub Actions.</p>
    <div class="project-tags">
      <span class="cv-tag">Python</span>
      <span class="cv-tag">FRED API</span>
      <span class="cv-tag">GitHub Actions</span>
      <span class="cv-tag">Plotly</span>
    </div>
    <div class="project-embed">
      <iframe src="https://danahagist.github.io/risk-regime-data/" title="Risk Regime Dashboard" loading="lazy"></iframe>
    </div>
    <a href="https://danahagist.github.io/risk-regime-data/" target="_blank" class="btn project-link">View full dashboard &rarr;</a>
  </div>

  <div class="project-card">
    <h3 class="project-title">Glenwood Grove Early Learning</h3>
    <p class="project-desc">Marketing site for a small in-home infant and preschool program, now closed. Five hand-written pages with a shared design system, a pricing and calendar page with an FAQ accordion, and no build step. This is an archived copy with contact details, bios, and the inquiry form removed.</p>
    <div class="project-tags">
      <span class="cv-tag">HTML</span>
      <span class="cv-tag">CSS</span>
      <span class="cv-tag">Vanilla JS</span>
      <span class="cv-tag">Cloudflare Workers</span>
    </div>
    <div class="project-embed">
      <iframe src="{{ '/glenwoodgrove/' | relative_url }}" title="Glenwood Grove Early Learning (archived site)" loading="lazy"></iframe>
    </div>
    <a href="{{ '/glenwoodgrove/' | relative_url }}" target="_blank" class="btn project-link">View archived site &rarr;</a>
  </div>

</div>

<!-- To add more projects, copy a project-card block above and fill in your details -->
