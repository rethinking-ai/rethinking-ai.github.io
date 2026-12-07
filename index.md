---
layout: default
title: "Rethinking AI: Sustainability and Frugality in the Era of Foundation Models"
edition: 2026
# Buttons below the edition switcher; `id` is the heading's anchor.
sections:
  - { title: "Motivation and Scope", id: motivation-and-scope }
  - { title: "Schedule", id: schedule }
  - { title: "Speakers", id: speakers }
  - { title: "Call for Posters", id: call-for-posters }
  - { title: "Organizers", id: organizers }
  - { title: "Contact", id: contact }
description: "Session @ <a href='https://ellis-unconference.github.io/' target='_blank'>ELLIS UnConference 2026</a>,<br> at Palais des Congrès de Paris <br> 2 Place de la Porte Maillot, 75017 Paris <br>  <br> 
  <strong>Tuesday, 8th December 2026</strong>"
---

# Motivation and Scope

Large pretrained foundation models now dominate vision, language, and multimodal research, and the shift carries steep environmental and societal costs: massive energy and water use during training, large carbon emissions, and resource-intensive hardware supply chains. Inference at planetary scale and the centralization of AI development in a handful of well-resourced actors compound these concerns. Despite growing awareness, the community still lacks standardized metrics and reporting practices: existing estimates of the footprint of AI vary by orders of magnitude, claims of “efficiency” are hard to verify, and rebound effects are difficult to detect. Academic incentives (state-of-the-art benchmarks, large-scale experiments, rapid iteration) further discourage frugal experimentation and the reporting of negative results.

<!--
This session is timely as NeurIPS 2026 and CVPR 2026 are piloting compute-reporting requirements, and because recent lifecycle studies call for governance frameworks that link AI development to planetary health.
-->

The session brings together researchers working on environmental impact measurement, life-cycle analysis, frugal and efficient ML, and policy.
**Takeaways for attendees:** (i) a shared vocabulary for measuring carbon, energy, water, and hardware footprint across the full ML lifecycle; (ii) an overview of the current state of the art in frugal AI; (iii) concrete publishing- and review-norm proposals raised by the speakers and the audience.

<!-- Previous Abstract (EurIPS 2025 copy)
# Abstract

As Artificial Intelligence systems grow in complexity and scale, so do their environmental and societal impact. This workshop explores the urgent need for rethinking AI in terms of sustainability, with a focus on ecological and environmental issues. Presentations and discussions will rely on two pillars: 
*Sustainability in AI*, focused on reducing the ecological footprint of machine learning research and deployment, and *AI for Sustainability*, highlighting applications to global environmental challenges. With an emphasis on introspection of current practices, the workshop aims to foster responsible innovation, shared metrics, and encourage the community to design methods that are efficient, accessible, and viable with constrained resources.
-->

# Schedule

Order and time of presentations to be confirmed.

| Time  |                 | Speaker | Title   |
| ----- | -------------------- | ------- | ----- |
| 14:00 | **Welcome & framing** | Organizers | |
| 14:10 | **Speaker 1** | [Antonio Orvieto](https://orvi.altervista.org/) | Challenges of Training Efficient Sequence Models |
| 14:35 | **Speaker 2** | [Olga Saukh](https://sites.google.com/view/olgasaukh/home) | Efficiency and Beyond: The Hard Problem of Frugal AI |
| 15:00 | **Speaker 3** | [Dan O'Neill](https://www.danoneill.org) | Aligning AI with Human Wellbeing and Environmental Sustainability |
| 15:25 | **Speaker 4** | [Gaël Varoquaux](https://gael-varoquaux.info/) | AI: is bigger actually better? |
| 15:50 | **Closing: commitments & next steps** | – | |

<!-- Previous schedule (EurIPS 2025 copy)
| Time  |                 | Speaker |    |
| ----- | -------------------- | ------- | ----- |
| 08:30 | **Welcome**          | –       |  |
| 08:40 | **Speaker 1**        | [Loïc Lannelongue]( https://www.lannelongue-group.org/)| Green Algorithms, Green DiSC and GREENER principles: making AI and research computing more environmentally sustainable|
| 09:35 | **Speaker 2**        | [Claire Monteleoni](https://team.inria.fr/arches/claire-monteleoni/)| AI Research  for Climate Change and Environmental Sustainability |
| 10:30 | ☕ **Coffee Break**   | –       | |
| 11:00 | **Poster Spotlights** | –       |  |
| 11:30 | **Poster Session**   | –       |  |
| 12:30 | 🍽️ **Lunch**        | –       |  |
| 13:30 | **Speaker 3** | [Bernd Ensing](http://www.compche.nl/ensing)| Learning a Neural Free-Energy Functional from Pair-Correlation Functions|
| 14:00 | **Speaker 4** | [Jan-Willem van de Meent](https://jwvdm.github.io/)| Variational Flow Matching: Efficient Generative Modeling for Scientific Discovery |
| 14:30 | **Speaker 5** | [Sina Samangooei](https://scholar.google.com/citations?user=bOfKAGQAAAAJ&hl=en)| The CuspAI Platform: Foundation Models, Search, and Agents for Materials Discovery |
| 15:00 | ☕ **Coffee Break**              | –              |  |
| 15:45 | 🎤 **Panel Discussion**         | All the speakers  |  |
| 16:45 | **Closing remarks**    | –              |  |
-->

<!-- Omitted for now (EurIPS 2025 copy): Accepted papers, Important Dates, Submission link, Call for Voluntary Reviewers
# Accepted papers

| Type | Title | Authors |
|--------|---------|---------|
| Short | [**Approximate Matrix Multiplication for Energy-Efficient Training of LLMs**](./assets/papers/1_Approximate_Matrix_Multiplic.pdf) | Nils Kasper, Anna Kazachkova, Rainer Schlosser, Ralf Herbrich | 
| Short | **Sustainable AI research? Researchers’ perceptions of the environmental impact of AI and emissions-feedback tools – a mixed methods study** | Theresa Willem, Marie Piraud | 
| Long | [**xLSTM Scaling Laws: Competitive Performance with Linear Time-Complexity**](./assets/papers/7_xLSTM_Scaling_Laws_Competiti.pdf) | Maximilian Beck, Kajetan Schweighofer, Sebastian Böck, Sebastian Lehner, Sepp Hochreiter | 
| Short | [**JumpLM - LLM Benchmarking and Interactive Performance Monitoring for higher GPU Utilization**](./assets/papers/8_JumpLM_LLM_Benchmarking_and_.pdf) | Lena Jurkschat, Anton Rygin, Elias Werner | 
| Short | [**NA-LR: Noise-Adaptive Low-Rank Parameterisation for Efficient Diffusion Models**](./assets/papers/9_NA_LR_Noise_Adaptive_Low_Ran.pdf) | Jingyuan Wang, Federico Ottomano, Yingzhen Li | 
| Long | [**Cut Less, Fold More: Model Compression through the Lens of Projection Geometry**](./assets/papers/12_Cut_Less_Fold_More_Model_Co.pdf) | Olga Saukh, Dong Wang, Haris Šikić, Yun Cheng, Lothar Thiele | 
| Long | [**Quant-Trim in Practice: Improved Cross-Platform Low-Bit Deployment on Edge NPUs**](./assets/papers/13_Quant_Trim_in_Practice_Impr.pdf) | Rayen Dhahri, Steffen Urban | 
| Long | [**Energy-Aware Benchmarking: A Case Study on Sampling Methods**](./assets/papers/14_Energy_Aware_Benchmarking_A.pdf) | Anna Kazachkova, Johann Ukrow, Sven Köhler, Nicolas Alder, Rainer Schlosser, Ralf Herbrich | 
| Long | [**KaVa: Latent Reasoning via Compressed KV-Cache Distillation**](./assets/papers/19_KaVa_Latent_Reasoning_via_C.pdf) | Anna Kuzina, Maciej Pióro, Paul N. Whatmough, Babak Ehteshami Bejnordi | 
| Short | **Position: From Abundance to Frugality. Why the Future of Frontier AI Depends on Data Reduction** | Sophia N. Wilson, Raghavendra Selvan, Sebastian Mair | 
| Long | **Climate And Resource Awareness is Imperative to Achieving Sustainable AI (and Preventing a Global AI Arms Race)** | Pedram Bakhtiarifard, Pınar Tözün, Christian Igel, Raghavendra Selvan | 
| Long | [**STaMP: Sequence Trasformation and Mixed Precision for Low-Precision Activation Quantization**](./assets/papers/29_STaMP_Sequence_Trasformatio.pdf) | Marco Federici, Riccardo Del Chiaro, Boris van Breugel, Markus Nagel, Paul N. Whatmough | 
| Long | **xLSTM Distillation: Achieving Teacher-Student Parity Through Efficient Hybrid Architectures** | Lukas Hauzenberger, Niklas Schmidinger, Thomas Schmied, Anamaria-Roberta Hartl, David Stap, Pieter-Jan Hoedt, Sebastian Böck, Günter Klambauer, Sepp Hochreiter | 
| Long | **Optimizing Large Language Models: Metrics, Energy Efficiency, and Case Study Insights** | Tahniat Khan, Soroor Motie, Sedef Akinli Kocak, Shaina Raza | 
| Short | **The impacts of AI on environmental sustainability and human well-being** | Noemi Luna Carmeno, Daniel Walton O'Neill, Tiago Domingos | 
| Short | [**Efficiency Will Not Lead to Sustainable Reasoning AI**](./assets/papers/35_Efficiency_Will_Not_Lead_to.pdf) | Philipp Wiesner, Daniel O'Neill, Francesca Larosa, Odej Kao | 
| Short | [**Modelling the Doughnut of social and planetary boundaries with frugal machine learning**](./assets/papers/36_Modelling_the_Doughnut_of_s.pdf) | Stefano Vrizzi, Daniel O'Neill | 
| Long | [**SpikeFit: Towards Optimal Deployment of Spiking Networks on Neuromorphic Hardware**](./assets/papers/37_SpikeFit_Towards_Optimal_De.pdf) | Ivan Kartashov, Mariia Pushkareva, Iakov Karandashev | 
| Long | [**Energy Scaling Laws for Diffusion Models: Quantifying Compute and Carbon Emissions in Image Generation**](./assets/papers/39_Energy_Scaling_Laws_for_Dif.pdf) |Aniketh Iyengar, Jiaqi Han, Boris Ruf, Vincent Grari, Marcin Detyniecki, Stefano Ermon  | 
| Long | **CacheSaver: A Modular Framework for Efficient, Affordable, and Reproducible LLM Inference** |Nearchos Potamitis, Lars Henning Klein, Bardia Mohammadi, Chongyang Xu, Attreyee Mukherjee, Laurent Bindschaedler, Niket Tandon, Akhil Arora  | 
| Long | [**TiME: Tiny Monolingual Encoders for Efficient NLP Pipelines**](./assets/papers/46_TiME_Tiny_Monolingual_Encod.pdf) | David Schulmeister, Valentin Hartmann, Lars Henning Klein, Robert West | 


# Important Dates

- **Submission Deadline:** ~~October 17th, 2025, 23:59 AoE~~
- **Accept / Reject notification:** ~~October 31st, 2025~~

# Submission link

Submissions will be managed through OpenReview: 
  - ~~<https://openreview.net/group?id=EurIPS.cc/2025/Workshop/RethinkingAI>~~ (*Submissions are closed*)
  - Note that newly created profiles on OpenReview *without an institutional email* will go through moderation process that *can take up to two weeks*. 

# Call for Voluntary Reviewers

We are currently seeking voluntary reviewers to assist in the evaluation of submissions. If you have relevant expertise and are willing to contribute your time and insights, please fill out our reviewer sign-up form: ~~<https://forms.gle/sVbzN9zs2UqyVc2n6>~~  
Reviewers must have an OpenReview account to participate. Your involvement will play a crucial role in ensuring the quality of the work presented at the workshop.
-->


<!--
# Call for Contributions

To be announced.
-->


<!-- Previous Call for Contributions (EurIPS 2025 copy)
We invite submissions to the **Rethinking AI** workshop, which will bring together researchers, practitioners, and policymakers to discuss the dual challenges of applying AI for environmental preservation and making AI itself more environmentally responsible.

The workshop will feature **two complementary tracks**:

## Track 1: Sustainability in AI

We aim to discuss the *environmental footprint of AI itself*. We encourage submissions that address:

- Measuring and reporting the carbon, energy, and water footprint of AI models
- Algorithmic and hardware efficiency (compression, pruning, quantization, frugal AI)
- Lifecycle impacts of AI infrastructure (training, deployment, hardware production and disposal)
- Socio-technical and governance perspectives on responsible AI development
- Position papers reflecting on current research norms and proposing strategies for sustainable AI practices

## Track 2: AI for Sustainability

We also welcome work that demonstrates how AI can contribute to tackling urgent environmental challenges. Submissions may include, but are not limited to, applications of machine learning for:

- Climate science and modeling
- Biodiversity monitoring and conservation
- Agriculture and food systems
- Renewable energy and grid optimization
- Sustainable urban planning and mobility
- Resource management and the circular economy

## Submission Guidelines

- We invite submissions of **novel and unpublished work**, as either **short papers** of at least 2 pages and up to 4 pages, or **long papers** of up to 9 pages. All page limits are excluding references and appendix. Submissions should follow [NeurIPS formatting style](https://neurips.cc/Conferences/2025/CallForPapers), the checklist can be optionally left out.
- **Published papers** can also be submitted in their original format, with the reviews included as supplementary material.
- We welcome *research papers, position papers, and case studies*. Accepted contributions are non-archival (not published in proceedings) and will be presented as posters, with selected works invited for short spotlight talks. We expect at least one author to present at the workshop.
-->

# Speakers

<div class="instructor">
<a href="https://orvi.altervista.org/" target="_blank">

<div class="instructorphoto"><img src="https://institute-tue.ellis.eu/uploads/person/image/9998186/thumb_ticker_sm_DSCF8503.JPG" width="7%"
> </div>
<div>Antonio Orvieto<br><small>ELLIS Institute Tübingen & MPI-IS</small></div>
</a>

</div>

<div class="instructor">
<a href="https://sites.google.com/view/olgasaukh/home" target="_blank">

<div class="instructorphoto"><img src="./assets/images/saukh_picture.jpg" width="7%"
> </div>
<div>Olga Saukh<br><small>Institute of Technical Informatics, TU Graz</small></div>
</a>

</div>

<div class="instructor">
<a href="https://www.danoneill.org" target="_blank">

<div class="instructorphoto"><img src="./assets/images/oneill_picture.jpg" width="7%" style="object-position: center 25%"
> </div>
<div>Dan O'Neill<br><small>University of Barcelona & University of Leeds</small></div>
</a>

</div>

<div class="instructor">
<a href="https://gael-varoquaux.info/" target="_blank">

<div class="instructorphoto"><img src="https://gael-varoquaux.info/pages/attachments/gael_varoquaux_2.jpg" width="7%"
> </div>
<div>Gaël Varoquaux<br><small>Inria</small></div>
</a>

</div>

<!-- Previous speaker (replaced by Gaël Varoquaux)
<div class="instructor">
<a href="https://perso.limsi.fr/annlor/" target="_blank">

<div class="instructorphoto"><img src="https://science.feedback.org/wp-content/uploads/2025/02/anne-300x300.jpg" width="7%"
> </div>
<div>Anne-Laure Ligozat<br><small>LISN - Université Paris-Saclay & ENSIIE</small></div>
</a>

</div>
-->

<!-- Previous speakers (EurIPS 2025 copy)
<div class="instructor">
<a href="https://www.lannelongue-group.org/" target="_blank">

<div class="instructorphoto"><img src="https://www.lannelongue-group.org/images/team/loic-lannelongue1.jpg" width="7%"
> </div>
<div>Loïc Lannelongue<br><small>University of Cambridge</small></div>
</a>

</div>

<div class="instructor">
<a href="https://team.inria.fr/arches/claire-monteleoni/" target="_blank">

<div class="instructorphoto"><img src="https://team.inria.fr/arches/files/2025/07/claire_monteleoni.jpeg" width="7%"
> </div>
<div>Claire Monteleoni<br><small>Inria</small></div>
</a>

</div>

<div class="instructor">
<a href="https://www.compchem.nl/staff_members/dr-ir-b-bernd-ensing" target="_blank">

<div class="instructorphoto"><img src="https://www.compchem.nl/wp-content/uploads/BerndEnsing.jpg" width="7%"
> </div>
<div>Bernd Ensing<br><small>University of Amsterdam</small></div>
</a>

</div>

<br>

<div class="instructor">
<a href="https://www.cusp.ai/" target="_blank">

<div class="instructorphoto"><img src="./assets/images/sina_picture.jpg" width="7%"
> </div>
<div>Sina Samangooei<br><small>CuspAI</small></div>
</a>
</div>

<div class="instructor">
<a href="https://jwvdm.github.io/" target="_blank">

<div class="instructorphoto"><img src="https://jwvdm.github.io/assets/images/jwvdm_headshot_small.jpg" width="7%"
> </div>
<div><small>Jan-Willem van de Meent</small><br><small>University of Amsterdam</small></div>
</a>

</div>
-->

# Call for Posters

We invite the submission of papers to be presented as posters at our session. We welcome recently accepted papers related to the following subjects: frugal and efficient ML, environmental impact measurement, life-cycle analysis, and policy.

Papers will be evaluated on a rolling basis.

- **Submission link:** <https://forms.gle/iCUqXb6DUZuHuynz6>
- **Deadline:** ~~November 30, 2026, at 23:59 AoE~~ December 7, 2026, at 11:59 AM CET (Paris Time)

**Notes:**
- Contributions are non-archival.
- Information about the accepted papers and the poster size will be communicated soon.
- To attend the session, you must be registered for the [ELLIS UnConference 2026](https://ellis-unconference.github.io/#registration).

# Organizers

<div class="instructor">
<a href="https://qbouniot.github.io/" target="_blank">

<div class="instructorphoto"><img src="https://www.eml-munich.de/team/quentin-bouniot.jpg" width="7%"
> </div>
<div>Quentin Bouniot<br><small>Télécom Paris</small></div>
</a>

</div>

<div class="instructor">
<a href="https://allauzen.github.io/" target="_blank">

<div class="instructorphoto"><img src="https://static.psl.eu/sites/default/files/styles/temoign_default/public/2026-04/capture_decran_2026-04-07_152753.png?itok=-vDbkw5v" width="7%" style="object-position: top"
> </div>
<div>Alexandre Allauzen<br><small>ESPCI Paris & Paris-Dauphine University, PSL</small></div>
</a>

</div>

<div class="instructor">
<a href="https://edouardoyallon.github.io/" target="_blank">

<div class="instructorphoto"><img src="https://edouardoyallon.github.io/edouardo.jpg" width="7%"
> </div>
<div>Edouard Oyallon<br><small>ISIR, Sorbonne University</small></div>
</a>

</div>

<div class="instructor">
<a href="https://scholar.google.com/citations?user=vAO0x74AAAAJ&hl=en" target="_blank">

<div class="instructorphoto"><img src="./assets/images/ivan_picture.jpg" width="7%"
> </div>
<div>Ivan Luiz De Moura Matos<br><small>Télécom Paris</small></div>
</a>

</div>

<!-- Previous organizer (EurIPS 2025 copy)
<div class="instructor">
<a href="https://www.eml-munich.de/people/zeynep-akata" target="_blank">

<div class="instructorphoto"><img src="https://www.eml-munich.de/team/zeynep-akata.jpg" width="20%">
</div>
<div>Zeynep Akata<br><small>TUM & Helmholtz Munich</small></div>
</a>
</div>
-->

## Scientific Committee

<div class="instructor">
<a href="https://perso.telecom-paristech.fr/fdalche/" target="_blank">

<div class="instructorphoto"><img src="https://perso.telecom-paristech.fr/fdalche/wp-content/uploads/2020/08/florence-dalche-buc-630x630-1.jpg" width="7%"
> </div>
<div>Florence d'Alché-Buc<br><small>Télécom Paris</small></div>
</a>

</div>

<div class="instructor">
<a href="https://enzotarta.github.io/index.html" target="_blank">

<div class="instructorphoto"><img src="https://enzotarta.github.io/assets/img/foto_recentequadrata.png" width="7%"
> </div>
<div>Enzo Tartaglione<br><small>Télécom Paris</small></div>
</a>

</div>

{% comment %} Omitted for now (EurIPS 2025 copy): Reviewers
# Reviewers

We thank all reviewers for their efforts!

<!-- Anna Kuzina
Lukas Hauzenberger
Nikolaus Kopp
Leander Girrbach
Gabriele Spadaro
Olga Saukh
Victor Quétu
Gokul Srinath Seetha Ram
Pedram Bakhtiarifard
Anna Kazachkova
Stefano Vrizzi
Rayen Dhahri
Sushant Mehta
Eva Feillet
Marco Federici -->

| Anna Kuzina | Lukas Hauzenberger | Nikolaus Kopp | Leander Girrbach |
| Gabriele Spadaro | Olga Saukh | Victor Quétu | Gokul Srinath Seetha Ram |
| Pedram Bakhtiarifard | Anna Kazachkova | Stefano Vrizzi | Rayen Dhahri | 
| Sushant Mehta | Eva Feillet | Marco Federici | |

# Sponsors

<div>
<a href="https://elias-ai.eu/" target="_blank">
<div><img src="https://elias-ai.eu/wp-content/uploads/2023/09/elias_logo_big-1.png" width="20%">
</div>
</a>
</div>

<div><img src="./assets/images/EN_FundedbytheEU_RGB_Monochrome.png" width="40%">
</div>

*This project has received funding from the European Union’s Horizon Europe research and innovation programme under grant agreement No. 101120237 (ELIAS).*  
{% endcomment %}

# Contact  


For any inquiry, you can reach out to: <rethinking-ai-workshop@googlegroups.com>





