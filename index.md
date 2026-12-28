---
layout: portfolio
---

<section id="about" class="page-section about-section" aria-labelledby="about-heading">
  <h2 id="about-heading">About</h2>
  <p>I am a master's student in the Department of Artificial Intelligence at Korea University, advised by Prof. Seong-Whan Lee. My research focuses on adaptive and generalizable AI for neural signal understanding, particularly invasive and non-invasive brain-computer interfaces (BCIs).</p>
  <p>I study how neural signals vary across individuals and recording sessions, and develop learning methods that remain effective under these changes. I am interested in extending this work toward clinical neural signal analysis and neural foundation models.</p>
  <div class="interests">
    <h3>Research Interests</h3>
    <ul class="interest-list">
      <li>Brain–Computer Interface</li>
      <li>Neural Signal Decoding</li>
      <li>Domain Generalization</li>
      <li>Foundation Models</li>
    </ul>
  </div>
</section>

<section id="research" class="page-section" aria-labelledby="research-heading">
  <div class="section-heading"><h2 id="research-heading">Selected Research</h2><span class="section-meta">2023 – Present</span></div>
  <article class="research-entry">
    <div class="entry-meta"><span>Oct. 2026 – Present</span><span class="status">Ongoing</span></div>
    <h3>Multiscale Brain Dynamics Modeling for Neurological Disorders</h3>
    <p class="topic-tags">Multiscale neuroscience · Neural dynamics · Foundation models</p>
    <p>Investigating spatiotemporal and cross-scale neural dynamics in epilepsy, Parkinson’s disease, and Alzheimer’s disease, toward a unified brain dynamics foundation model.</p>
    <p class="my-work"><strong>My work:</strong> Neural data integration, graph-based dynamics modeling, and cross-scale representation learning.</p>
  </article>
  <article class="research-entry">
    <div class="entry-meta"><span>Sep. 2026 – Present</span><span class="status">Ongoing</span></div>
    <h3>Calibration-Free Intracortical Speech Decoding via Temporal Domain Generalization</h3>
    <p class="topic-tags">Invasive BCI · Neural drift · Temporal generalization</p>
    <p>Investigating longitudinal neural variability and developing adaptive neural decoders for speech decoding in unseen recording sessions without target-session calibration.</p>
    <p class="my-work"><strong>My work:</strong> Neural trajectory analysis, temporal modeling, decoder design and experimental evaluation.</p>
  </article>
  <article class="research-entry">
    <div class="entry-meta"><span>Jan. – Oct. 2026</span><span class="status">Manuscript under revision</span></div>
    <h3>Adaptive Spectral Token Learning for EEG-Based Intention Decoding Under Open-Ended Speech</h3>
    <p class="topic-tags">EEG · Spectral representations · Cross-subject generalization</p>
    <p>Exploring adaptive spectral representations for intention decoding during freely generated speech, using EEG data paired with audio. The study draws on 22,500 trials from 25 participants.</p>
    <p class="my-work"><strong>My work:</strong> EEG and speech data acquisition, Model development, spectral token learning and neural decoding evaluation.</p>
  </article>
  <article class="research-entry">
    <div class="entry-meta"><span>Aug. 2025 – Present</span><span class="status">Ongoing</span></div>
    <h3>Clinical EEG Dataset Development for Patients with Speech and Language Disorders</h3>
    <p class="topic-tags">Clinical EEG · Dataset development · Speech disorders</p>
    <p>Contributing to a multi-session EEG dataset for overt, imagined and whispered speech in individuals with dysarthria and aphasia. The dataset manuscript describes 21 participants and 31 task sessions.</p>
    <p class="my-work"><strong>My work:</strong> Clinical EEG data collection.</p>
  </article>
  <article class="research-entry">
    <div class="entry-meta"><span>Sep. – Dec. 2023</span><span class="status">Completed</span></div>
    <h3>Deep SSVEP Speller Implementation</h3>
    <p class="topic-tags">EEG · SSVEP · BCI implementation</p>
    <p>Implemented and evaluated an SSVEP-based speller, porting the model implementation from MATLAB to Python.</p>
    <p class="my-work"><strong>My work:</strong> Model implementation and dataset evaluation.</p>
  </article>
</section>

<section id="publications" class="page-section" aria-labelledby="publications-heading">
  <h2 id="publications-heading">Publications</h2>
  {% assign groups = "journal|Journal Manuscripts,international|International Conferences,domestic|Domestic Conferences" | split: "," %}
  {% for group in groups %}
    {% assign parts = group | split: "|" %}
    {% assign entries = site.data.publications.main | where: "category", parts[0] %}
    {% if entries.size > 0 %}
    <div class="publication-group">
      <h3 class="group-title">{{ parts[1] }}</h3>
      {% for paper in entries %}
      <article class="record">
        <h4 class="record-title">{{ paper.title | escape }}</h4>
        <p class="authors">{{ paper.authors }}</p>
        <p class="venue"><em>{{ paper.conference | escape }}</em>{% if paper.notes %} · {{ paper.notes | escape }}{% endif %}</p>
        {% if paper.url %}<a class="record-link" href="{{ paper.url }}">Conference / publication website</a>{% endif %}
      </article>
      {% endfor %}
    </div>
    {% endif %}
  {% endfor %}
</section>

<section id="patents" class="page-section" aria-labelledby="patents-heading">
  <h2 id="patents-heading">Patents</h2>
  <article class="record patent">
    <h3 class="record-title">Electroencephalogram-Based User Intent Inference Device and Method Using Sentence-Level Alignment Regardless of Input Form</h3>
    <p class="authors"><strong>Seung-Han Kim</strong>, Ha-Na Jo, Jung-Sun Lee, Seong-Whan Lee</p>
    <p class="record-detail">Korean patent application No. 10-2026-0127228</p>
  </article>
  <article class="record patent">
    <h3 class="record-title">User-Personalized Method and System for Interpreting Atypical User Intent Expressions Based on Biosignals</h3>
    <p class="authors"><strong>Seung-Han Kim</strong>, Ha-Na Jo, Seo-Hyun Lee, Seong-Whan Lee</p>
    <p class="record-detail">Korean patent application No. 10-2025-0182664</p>
  </article>
</section>

<section id="experience" class="page-section" aria-labelledby="experience-heading">
  <h2 id="experience-heading">Research Experience</h2>
  <div class="timeline">
    <article class="timeline-entry">
      <p class="timeline-date">Mar. 2025 – Present</p>
      <div><h3>Graduate Student Researcher</h3><p class="institution">Pattern Recognition &amp; Machine Learning Lab, Korea University</p><p>Deep learning models for neural signal decoding, biosignal analysis, and cross-domain generalization.</p></div>
    </article>
    <article class="timeline-entry">
      <p class="timeline-date">Dec. 2023 – May 2024</p>
      <div><h3>Research Student</h3><p class="institution">Affective Artificial Intelligence Lab</p><p>Built a VR-BCI interface in Unity and implemented SSVEP-based object control.</p></div>
    </article>
  </div>
</section>

<section id="education" class="page-section" aria-labelledby="education-heading">
  <h2 id="education-heading">Education</h2>
  <div class="timeline">
    <article class="timeline-entry">
      <p class="timeline-date">Mar. 2025 – Present</p>
      <div><h3>Korea University</h3><p class="institution">M.S. Student in Artificial Intelligence · Seoul, Korea</p><p>Advisor: Prof. Seong-Whan Lee</p></div>
    </article>
    <article class="timeline-entry">
      <p class="timeline-date">Mar. 2019 – Feb. 2025</p>
      <div><h3>Inha University</h3><p class="institution">B.S. in Electronic Engineering · Incheon, Korea</p><p>Advisor: Prof. ByungHyung Kim</p></div>
    </article>
  </div>
</section>

<section id="contact" class="page-section contact-section" aria-labelledby="contact-heading">
  <h2 id="contact-heading">Contact</h2>
  <p>Feel free to contact me about neural AI research and potential collaborations.</p>
  {% if site.email %}<p><a href="mailto:{{ site.email }}">{{ site.email }}</a></p>{% endif %}
  {% if site.cv_link %}<p><a href="{{ site.cv_link | relative_url }}" target="_blank" rel="noopener">Download public CV (PDF)</a></p>{% endif %}
</section>
