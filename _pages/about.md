---
layout: about
title: about
permalink: /
subtitle: AI Agent Systems &bull; Java Backend Development &bull; AWS Cloud &bull; Serverless IoT

selected_papers: false # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false

latest_posts:
  enabled: true
  scrollable: false
  limit: 5
---

<div class="about-section">
  <h3 class="section-title"><i class="fa-solid fa-diagram-project section-icon"></i> AI Engineering &amp; Agent Workflows</h3>
  <p class="section-intro">My recent work treats coding agents as software delivery infrastructure—designing the orchestration, runtime boundaries, and verification loops needed to run autonomous work safely against real repositories. Full write-ups live under <a href="/blog/category/ai/">AI articles</a>:</p>

  <div class="feature-card-list">
    <div class="feature-card">
      <div class="feature-title">Parallel Multi-Agent Orchestration</div>
      <p class="feature-desc">Designed <a href="https://github.com/nobudev7/ai-orchestration">nobudev7/ai-orchestration</a> on Herdr so a thin orchestrator delegates repository and research tasks to parallel interactive workers (Antigravity, Claude Code, Codex). Deterministic mechanics live in tested Bash/Python tooling with offline mocked tests, outlive-parent durability, idle tab archiving, and two-tier session resumption. Read more: <a href="/blog/2026/Orchestrating-AI-Coding-Agents-with-Herdr-Parallel-Workers-and-Resumable-State/">Orchestrating Coding Agents with Herdr</a>.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">Runtime Cells &amp; Harness Architecture</div>
      <p class="feature-desc">Examined the infrastructure behind hosted personal agents—mapping Linux container isolation, ephemeral root overlays paired with persistent user volumes, tiered context injection (durable memory vs. on-demand skill and connector catalogs), and scheduled jobs that treat silence as an explicit tool outcome. Read more: <a href="/blog/2026/inside-muse/">Inside Muse</a>.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">Security Boundaries &amp; Reviewable Autonomy</div>
      <p class="feature-desc">Defined practical guardrails for VM-isolated PR delivery: narrowest-scope credentials (single-repo deploy keys and OAuth GitHub Apps instead of browser sessions or pasted tokens), branch-only pushes, separate author/committer attribution, explicit human approval for console auth and merges, and diagnosing sandbox synthetic-DNS SSRF failures without modifying application code. Read more: <a href="/blog/2026/Using-Muse-as-a-Coding-Agent-From-a-VM-Clone-to-a-Merged-Pull-Request/">Using Muse as a Coding Agent</a>.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">Scoped Upgrade &amp; Verification Workflows</div>
      <p class="feature-desc">Used structured pre-flight dependency audits and two-stage upgrade planning to complete an in-place <a href="/blog/2026/Upgrading-a-Long-Running-Hobby-Site-from-Drupal-10-to-11/">Drupal 10.6 to 11.4 upgrade</a> (Symfony 7.4, jQuery 4) in two days with a sub-15-minute production cutover—isolating contrib regressions and a Bootstrap 4 compatibility shim ahead of deploy.</p>
    </div>
  </div>
</div>

<hr class="section-divider">

<div class="about-section">
  <h3 class="section-title"><i class="fa-solid fa-server section-icon"></i> Distributed Systems & Search Architecture</h3>
  <p class="section-intro">As a long-time backend engineer and engineering leader, I specialize in high-throughput Java platforms, resilient API design, and distributed architectures that power global search products. My day-to-day focus balances technical strategy with hands-on systems design:</p>

  <div class="feature-card-list">
    <div class="feature-card">
      <div class="feature-title">Streaming & High-Throughput Sync</div>
      <p class="feature-desc">Architecting event-driven messaging pipelines (Kafka) processing 24+ million queries daily, and real-time synchronization systems handling 10+ million live updates per day.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">Resilient Data Layers</div>
      <p class="feature-desc">Optimizing low-latency distributed caching layers, designing custom parsing engines for high-dimensional data, and migrating complex backend APIs to modern microservices.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">Engineering Leadership</div>
      <p class="feature-desc">Guiding vertical backend engineering teams with Agile methodologies, shifting team focus from narrow siloed domains to end-to-end architectural breadth, and fostering cross-functional alignment across Frontend, Product, and Design.</p>
    </div>
  </div>
</div>

<hr class="section-divider">

<div class="about-section">
  <h3 class="section-title"><i class="fa-solid fa-microchip section-icon"></i> From Silicon to the Cloud</h3>
  <p class="section-intro">My passion for software began with a degree in Physics and years developing low-level laboratory instrument drivers. That physical intuition drives my personal projects, where I bridge bare-metal hardware with the cloud:</p>

  <div class="feature-card-list">
    <div class="feature-card">
      <div class="feature-title">Embedded Drivers & Sensors</div>
      <p class="feature-desc">Authoring open-source Python drivers on Raspberry Pi (such as <a href="/projects/">c4002-python</a> for 24GHz mmWave radar), implementing UART binary framing, background noise calibration routines, and real-time presence tracking.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">Serverless Cloud Telemetry</div>
      <p class="feature-desc">Architecting zero-maintenance, serverless IoT pipelines on AWS (<a href="/projects/">PiLambdaChart</a>, <a href="/projects/">sumpdata</a>)—ingesting edge sensor data into DynamoDB, generating automated charts via scheduled Java Lambda functions, and distributing interactive dashboards globally through Amazon CloudFront and S3.</p>
    </div>
  </div>
</div>

<hr class="section-divider">

<div class="about-section">
  <h3 class="section-title"><i class="fa-solid fa-layer-group section-icon"></i> Full-Stack Craft & Modern Workflows</h3>
  <p class="section-intro">I believe that strong backend systems should be paired with refined user experiences and efficient developer loops:</p>

  <div class="feature-card-list">
    <div class="feature-card">
      <div class="feature-title">Independent Full-Stack Systems</div>
      <p class="feature-desc">Crafting polished personal tools like <a href="/projects/">Marginalia</a>—a private, typography-focused RSS reader built on Java 25, Spring Boot, and React 19.</p>
    </div>
    <div class="feature-card">
      <div class="feature-title">The Journal</div>
      <p class="feature-desc">This site is my open notebook. Check out my featured systems under <a href="/projects/">Projects</a> and read technical deep-dives, multi-cloud migrations, and operational notes in the <a href="/blog/">Blog</a>.</p>
    </div>
  </div>
</div>

<hr class="section-divider section-divider-latest">
