---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* Ph.D. in Computer Science, Hong Kong University of Science and Technology (HKUST), 2024--Present
  *Supervisor: Prof. Junxian He*
* B.Eng., Shanghai Jiao Tong University (SJTU), 2020--2024
  *Awarded Zhiyuan Honor Scholarship*

Work experience
======
* Feb 2025 -- Present: Research Intern
  * MINIMAX

* Jun 2024 -- Sep 2024: Research Intern
  * Tencent WXG
  * Advisor: Zifei Shan

* Jun 2023 -- Dec 2023: Research Intern
  * Shanghai AI Lab
  * Advisor: Prof. Yu Cheng

Skills
======
* Programming Languages
  * Python
  * C++
  * CUDA
* Frameworks & Libraries
  * PyTorch
  * Hugging Face Transformers
  * JAX
* Research Areas
  * Natural Language Processing
  * Machine Learning
  * Large Language Models (LLM)
  * Vision-Language Models (VLM)
  * Reinforcement Learning
  * LLM Reasoning
  * Hallucination Detection & Mitigation
  * Model Interpretability

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
  
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
Service and leadership
======
* Reviewer for top-tier NLP/ML conferences (EMNLP, ICML, NeurIPS, etc.)