---
layout: homepage
---

## About Me

I am a master's student in the Department of Artificial Intelligence at Korea University, advised by Prof. Seong-Whan Lee, and a graduate researcher at the Pattern Recognition & Machine Learning Lab.

My research focuses on developing robust and generalizable AI models for invasive and non-invasive neural signals. I study neural variability across individuals and recording sessions, with the goal of enabling reliable neural decoding in previously unseen conditions. I am also interested in extending this work toward neural foundation models and clinically relevant biosignal analysis.

## Research Interests

- **Brain–Computer Interfaces (BCIs):** invasive and non-invasive neural decoding, speech BCIs
- **Neural Signal Decoding:** EEG and intracortical signal analysis, spectral representation learning
- **Domain Generalization:** cross-subject and cross-session generalization, temporal neural variability, calibration-free decoding
- **Neural Foundation Models:** transferable representations for diverse neural and biosignal tasks

## Selected Research Projects

### Calibration-Free Intracortical Speech Decoding via Temporal Domain Generalization
*Sep. 2026 – Present | Korea University*

Investigating longitudinal neural variability and developing adaptive neural decoders for unseen recording sessions without target-session calibration.

### Adaptive Spectral Token Learning for EEG-Based Intention Decoding Under Open-Ended Speech
*Jan. – Oct. 2026 | Korea University*

Developed adaptive spectral representation learning methods for EEG-based intention decoding and evaluated cross-subject generalization.

### Clinical EEG Dataset Development for Patients with Speech and Language Disorders
*Oct. 2025 – Present | Korea University*

Contributing to clinical EEG data collection and the development of a multi-session neural signal dataset for speech-related paradigms.

### Deep SSVEP Speller Implementation
*Sep. – Dec. 2023 | Affective Artificial Intelligence Lab*

Implemented an SSVEP-based speller by porting the model from MATLAB to Python and evaluated its performance on EEG datasets.

## Manuscripts and Publications

<ul>
{% for paper in site.data.publications.main %}
  <li style="margin-bottom: 1rem;">
    <strong>{{ paper.title }}</strong><br>
    {{ paper.authors }}<br>
    <em>{{ paper.conference }}</em>{% if paper.notes %} — {{ paper.notes }}{% endif %}
  </li>
{% endfor %}
</ul>

## Research Experience

- **Graduate Student Researcher**, Pattern Recognition & Machine Learning Lab, Korea University (Mar. 2025 – Present)
  - Deep learning for neural signal decoding, biosignal analysis, and cross-domain generalization.
- **Research Student**, Affective Artificial Intelligence Lab (Dec. 2023 – May 2024)
  - Built a VR-BCI interface in Unity and implemented SSVEP-based object control.

## Education

- **Korea University**, M.S. Student in Artificial Intelligence (Mar. 2025 – Present)
  - Advisor: Prof. Seong-Whan Lee
- **Inha University**, B.S. in Electronic Engineering (Mar. 2019 – Feb. 2025)
  - Advisor: Prof. ByungHyung Kim

## Patent Applications

- **Electroencephalogram-Based User Intent Inference Device and Method Using Sentence-Level Alignment Regardless of Input Form** — Korean patent application no. 10-2026-0127228.
- **User-Personalized Method and System for Interpreting Atypical User Intent Expressions Based on Biosignals** — Korean patent application no. 10-2025-0182664.

## Contact

For research inquiries, please contact me at [s_h_kim@korea.ac.kr](mailto:s_h_kim@korea.ac.kr).
