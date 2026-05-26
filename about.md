---
layout: about
title: Anirban Bagchi
permalink: /
---

<section class="about-hero">
  {% if site.author.avatar and site.author.avatar != "" %}
    <img src="{{ site.author.avatar }}" alt="{{ site.author.name }}" class="about-avatar about-avatar-img" />
  {% else %}
    <div class="about-avatar" aria-hidden="true">AB</div>
  {% endif %}
  <div class="about-hero-info">
    <h1 class="about-name">Anirban Bagchi</h1>
    <p class="about-role">Data Architecture &amp; Engineering Leader</p>
    <p class="about-location">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
      Chicago, IL
    </p>
    <div class="about-links">
      <a href="https://github.com/anirbanbagchi" class="about-link" target="_blank" rel="noopener">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M12 2C6.477 2 2 6.477 2 12c0 4.418 2.865 8.166 6.839 9.489.5.092.682-.217.682-.482 0-.237-.009-.868-.013-1.703-2.782.604-3.369-1.342-3.369-1.342-.454-1.154-1.11-1.462-1.11-1.462-.908-.62.069-.608.069-.608 1.003.07 1.531 1.03 1.531 1.03.892 1.529 2.341 1.087 2.91.831.092-.646.35-1.086.636-1.336-2.22-.253-4.555-1.11-4.555-4.943 0-1.091.39-1.984 1.029-2.683-.103-.253-.446-1.27.098-2.647 0 0 .84-.269 2.75 1.025A9.578 9.578 0 0 1 12 6.836a9.59 9.59 0 0 1 2.504.337c1.909-1.294 2.747-1.025 2.747-1.025.546 1.377.203 2.394.1 2.647.64.699 1.028 1.592 1.028 2.683 0 3.842-2.339 4.687-4.566 4.935.359.309.678.919.678 1.852 0 1.336-.012 2.415-.012 2.743 0 .267.18.578.688.48C19.138 20.163 22 16.418 22 12c0-5.523-4.477-10-10-10z"/></svg>
        GitHub
      </a>
      <a href="https://www.linkedin.com/in/bagchianirban/" class="about-link" target="_blank" rel="noopener">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
        LinkedIn
      </a>
      <a href="mailto:Anirban.Bagchi.in@gmail.com" class="about-link">
        <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><rect x="2" y="4" width="20" height="16" rx="2"/><polyline points="2,4 12,13 22,4"/></svg>
        Email
      </a>
      <a href="/writing" class="about-link about-link--primary">
        Read my writing &rarr;
      </a>
    </div>
  </div>
</section>

<div class="kpi-grid">
  <div class="kpi-card">
    <div class="kpi-number" data-count="14" data-suffix="+">14+</div>
    <div class="kpi-label">Years of Experience</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-number" data-count="10">10</div>
    <div class="kpi-label">Certifications</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-number" data-count="360" data-suffix="h+">360h+</div>
    <div class="kpi-label">Annual Hours Saved</div>
    <div class="kpi-sublabel">via compliance automation</div>
  </div>
  <div class="kpi-card">
    <div class="kpi-number kpi-number--sm">AWS &amp; Azure</div>
    <div class="kpi-label">Cloud Platforms</div>
  </div>
</div>

<p class="about-summary">Data Architecture and Engineering leader with 14 years of experience designing and building scalable, secure, and analytics-ready data platforms across AWS and Azure. Combines deep expertise in Data Architecture — Data Modeling, Data Warehousing, and Data Governance — with hands-on engineering in Python, C#, SQL, Spark, and .NET to deliver end-to-end data solutions.</p>

<h2 class="about-section-title">Featured Work</h2>

<div class="works-grid">
  <div class="work-card">
    <h3 class="work-title">Global Customer Data Hub</h3>
    <p class="work-desc">Designed enterprise data architecture for a global financial company, enabling worldwide transactions, analytics, and regulatory reporting using Medallion architecture on Azure Databricks and Delta Lake.</p>
    <div class="work-tags">
      <span class="work-tag">Azure Databricks</span>
      <span class="work-tag">Delta Lake</span>
      <span class="work-tag">Medallion</span>
    </div>
  </div>

  <div class="work-card">
    <h3 class="work-title">PHI/HIPAA-Compliant Data Platform</h3>
    <p class="work-desc">Architected a fully compliant data platform at a MedTech company with automated data classification, fine-grained access control, and end-to-end observability via Datadog.</p>
    <div class="work-tags">
      <span class="work-tag">HIPAA / PHI</span>
      <span class="work-tag">Datadog</span>
      <span class="work-tag">Data Classification</span>
    </div>
  </div>

  <div class="work-card">
    <h3 class="work-title">Enterprise MDM Migration</h3>
    <p class="work-desc">Led migration from legacy mainframe MDM to Azure, transitioning full-refresh batch processes to delta-based pipelines and building match/merge and data stewardship workflows at scale.</p>
    <div class="work-tags">
      <span class="work-tag">Azure</span>
      <span class="work-tag">MDM</span>
      <span class="work-tag">Delta Pipelines</span>
    </div>
  </div>

  <div class="work-card">
    <h3 class="work-title">SOX Compliance Automation</h3>
    <p class="work-desc">Built deployment and approval workflow automation at a mortgage servicer, eliminating manual audit steps and improving SOX compliance — recovering over 360 engineer-hours per year.</p>
    <div class="work-tags">
      <span class="work-tag">SOX</span>
      <span class="work-tag">Workflow Automation</span>
      <span class="work-tag">Python</span>
    </div>
  </div>

  <div class="work-card">
    <h3 class="work-title">Lakehouse &amp; Real-Time Pipelines</h3>
    <p class="work-desc">Built scalable batch and streaming data pipelines using Apache Spark, Kafka, Redpanda, and Airflow across financial and healthcare domains, powering near-real-time analytics.</p>
    <div class="work-tags">
      <span class="work-tag">Apache Spark</span>
      <span class="work-tag">Kafka</span>
      <span class="work-tag">Airflow</span>
      <span class="work-tag">Redpanda</span>
    </div>
  </div>
</div>

<div class="about-bottom-grid">
  <div class="about-bottom-col">
    <h2 class="about-section-title">Employment</h2>
    <div class="ab-timeline">
      <div class="ab-timeline-item">
        <div class="ab-timeline-dot ab-timeline-dot--current"></div>
        <div class="ab-timeline-body">
          <span class="ab-timeline-period">2025 &ndash; Present</span>
          <span class="ab-timeline-company">Edwards Lifesciences</span>
        </div>
      </div>
      <div class="ab-timeline-item">
        <div class="ab-timeline-dot"></div>
        <div class="ab-timeline-body">
          <span class="ab-timeline-period">2021 &ndash; 2025</span>
          <span class="ab-timeline-company">StoneX Group Inc.</span>
        </div>
      </div>
      <div class="ab-timeline-item">
        <div class="ab-timeline-dot"></div>
        <div class="ab-timeline-body">
          <span class="ab-timeline-period">2012 &ndash; 2021</span>
          <span class="ab-timeline-company">Cognizant Technology Solutions</span>
        </div>
      </div>
    </div>
  </div>

  <div class="about-bottom-col">
    <h2 class="about-section-title">Certifications</h2>
    <ul class="cert-list">
      <li class="cert-item"><span class="cert-dot"></span>Azure Databricks Platform Architect</li>
      <li class="cert-item"><span class="cert-dot"></span>AWS Databricks Platform Architect</li>
      <li class="cert-item"><span class="cert-dot"></span>DP-200: Implementing Azure Data Solutions</li>
      <li class="cert-item"><span class="cert-dot"></span>AZ-900: Azure Fundamentals</li>
      <li class="cert-item"><span class="cert-dot"></span>Databricks Lakehouse Fundamentals</li>
      <li class="cert-item"><span class="cert-dot"></span>Databricks Generative AI Fundamentals</li>
      <li class="cert-item"><span class="cert-dot"></span>Azure SQL DBA</li>
      <li class="cert-item"><span class="cert-dot"></span>ITIL 2011 Foundation</li>
      <li class="cert-item"><span class="cert-dot"></span>Advanced AI Apps with Prompt Flow</li>
      <li class="cert-item"><span class="cert-dot"></span>DevOps for DBA</li>
    </ul>

    <h2 class="about-section-title about-section-title--spaced">Education</h2>
    <div class="edu-card">
      <p class="edu-degree">B.Tech, Computer Science &amp; Engineering</p>
      <p class="edu-school">West Bengal University of Technology</p>
      <p class="edu-year">2007 &ndash; 2011</p>
    </div>
  </div>
</div>

<script>
(function() {
  var nums = document.querySelectorAll('.kpi-number[data-count]');
  if (!nums.length || !window.IntersectionObserver) return;
  var observer = new IntersectionObserver(function(entries) {
    entries.forEach(function(entry) {
      if (!entry.isIntersecting) return;
      var el = entry.target;
      var target = parseInt(el.dataset.count, 10);
      var suffix = el.dataset.suffix || '';
      var duration = 900;
      var start = performance.now();
      function tick(now) {
        var p = Math.min((now - start) / duration, 1);
        var eased = 1 - Math.pow(1 - p, 3);
        el.textContent = Math.round(eased * target) + suffix;
        if (p < 1) requestAnimationFrame(tick);
      }
      requestAnimationFrame(tick);
      observer.unobserve(el);
    });
  }, { threshold: 0.6 });
  nums.forEach(function(n) { observer.observe(n); });
})();
</script>
