# Passive Wireless Detection of Non-cooperative UAV: Challenges and Possible Directions

**Zhenkun Liu, Junsheng Mu, Xing Fan, Zhiyu Dai, and Zhiyue Zhang**<br>
School of Information and Communication Engineering, Beijing University of Posts and Telecommunications

> Efficient feature extraction · Adaptive multimodal sensing · Air-ground collaboration

<p align="center">
  <a href="figures/challenges-concept.pdf">
    <img src="assets/challenges-cover.png" alt="Conceptual overview of limited detection coverage, limited information content, and lack of flexibility, with their corresponding research directions" width="100%">
  </a>
</p>

<p align="center"><em>Conceptual challenge overview (development version).</em> <a href="figures/challenges-concept.pdf">View PDF</a></p>

[Overview](#overview) · [Challenges](#challenges) · [Research directions](#research-directions) · [Figure downloads](#figure-downloads) · [Citation](#citation)

## Overview

Reliable detection of non-cooperative unmanned aerial vehicles (UAVs) is essential for airspace awareness and public safety in low-altitude wireless networks (LAWN). Passive wireless detection exploits UAV-emitted radio frequency (RF) signals to support monitoring without transmitting probing signals. Its practical performance is constrained by weak observations, incomplete sensing information, and spatial blind spots.

This repository presents the paper's research perspective through its original illustrations, PDF figures, and editable PowerPoint sources. Three connected questions organize the discussion:

1. **How can more task-relevant information be extracted from weak RF observations with limited computation?**
2. **Which auxiliary observations should be acquired and fused when RF information is insufficient?**
3. **How should sensing nodes move and cooperate when fixed observation geometry becomes inadequate?**

<p align="center">
  <img src="assets/overview.png" alt="Urban UAV sensing scenario combining RF, optical, radar, and mobile aerial sensing nodes" width="720">
</p>

<p align="center"><em>Passive RF sensing is complemented by optical and radar observations and by the adjustable observation geometry of aerial nodes.</em></p>

## Challenges

The paper connects detection coverage, information content, and sensing flexibility to three different constraints on the observations available to a sensing network.

| Challenge | Underlying constraint | Corresponding direction |
| --- | --- | --- |
| **Limited detection coverage** | Propagation loss, multipath, and interference obscure useful RF structures, while edge nodes have limited processing resources. | Efficient extraction and reuse of time-frequency and spatial information. |
| **Limited information content** | RF observations alone do not consistently provide all the appearance, range, and motion information required by a task. Additional modalities can also introduce redundancy and unreliable evidence. | Task-driven modality selection, synchronization, and reliability-aware fusion. |
| **Lack of flexibility** | Fixed node locations and antenna orientations leave spatial blind spots. Aerial movement changes both sensing geometry and network conditions. | Closed-loop air-ground coordination of node movement, topology, and information exchange. |

![Three challenges in passive wireless UAV detection: limited coverage, limited information content, and lack of flexibility](assets/challenges.png?v=1e1066fd)

[View PDF](figures/challenges.pdf) · [Download editable PowerPoint](figures/challenges.pptx)

## Research directions

### 1. Efficient feature extraction from weak RF observations

Wider effective coverage requires more useful information to be recovered from the observations already available at an edge node. The first direction therefore emphasizes **information extraction efficiency** for classification and direction-of-arrival (DoA) estimation.

- **Spectrogram-specific recognition.** A spectrogram-specific neural network (SSNN) can be designed to distinguish relatively stable spectral structures from temporal activity and cyclostationary patterns. Feature extraction is tailored to the different physical meanings of the frequency and time dimensions, reducing redundant processing while preserving discriminative cues.
- **Covariance-enhanced DoA estimation.** A compact data-driven model can enhance degraded sample covariance matrices before model-driven direction estimation. The aim is to recover useful inter-element correlations under low signal-to-noise ratio (SNR), multipath, interference, and limited-snapshot conditions while retaining physical interpretation.
- **Shared processing across tasks.** Common preprocessing and reusable representations can be shared between classification and DoA estimation, with task-specific processing retained where their information requirements differ.

The intended benefit is more reliable use of weak RF evidence within an affordable computation budget.

![Efficient RF feature extraction combining covariance enhancement, DoA estimation, and spectrogram-specific recognition](assets/efficient-feature-extraction.png?v=6d44b33d)

[View PDF](figures/1.pdf) · [Download editable PowerPoint](figures/1.pptx)

### 2. Task-driven multimodal assistance

Auxiliary modalities should be selected according to the information missing from the current task and the reliability of the available observations. Their contribution can change with lighting, blockage, target motion, RF interference, and resource availability.

| Assistance mechanism | Complementary information | Coordination principle |
| --- | --- | --- |
| **Optical-enabled RF detection** | Target appearance and direction, together with observations of obstacles and possible reflection structures. | Visual priors are calibrated against RF observations; unreliable or outdated priors receive less weight. |
| **Radar-enabled RF detection** | Target range, radial velocity, angle, and track continuity. | Motion and geometry estimates guide the selection and alignment of RF observations, with uncertainty reflected in the strength of the constraints. |
| **Coordinated optical-radar assistance** | Environmental structure and target motion provide complementary explanations for changing RF observations. | Asynchronous observations are associated with the same target state, and auxiliary information is selected according to its contribution to the remaining task uncertainty. |
| **Passive RF-guided active sensing** | Coarse RF detections identify candidate regions; active sensing supplies additional physical information when required. | Active sensing is invoked according to refinement needs and available communication and sensing resources. |

![Optical, radar, coordinated optical-radar, and passive RF-guided active sensing mechanisms](assets/multimodal-rf-sensing.png)

[View PDF](figures/2.pdf) · [Download editable PowerPoint](figures/2.pptx)

#### Passive wireless guidance for ISAC base stations

An integrated sensing and communication (ISAC) base station (BS) can use preliminary RF detections to narrow its search region. When further refinement is needed and resources are available, directional active sensing can supplement the passive observations with range and motion information. The results can then be associated with RF protocol and device-fingerprint features for target confirmation and tracking.

The following additional illustration expands this workflow from passive guidance to resource allocation, active sensing, and multi-node association.

![Passive RF guidance for networked and single-cell ISAC base-station sensing](assets/passive-guided-isac.png)

[View PDF](figures/3.pdf) · [Download editable PowerPoint](figures/3.pptx)

### 3. Adaptive air-ground collaborative sensing

Ground nodes provide persistent monitoring, while aerial nodes can be scheduled to obtain complementary observations in weakly covered regions. Their movement changes observation geometry, communication links, and remaining energy, so sensing and node scheduling must be coordinated in a feedback loop.

Four mechanisms are considered:

1. **Task-driven aerial topology adaptation:** adjust node arrangements according to target state, coverage needs, communication conditions, and available resources.
2. **Node failure recovery:** coordinate task reassignment and node movement when failures or energy depletion reduce coverage or observation quality.
3. **Multidimensional synchronization:** align heterogeneous observations using timestamp handling, state prediction, and adaptive fusion windows under uncertain delays and target motion.
4. **Task-oriented semantic communication:** exchange compact, relevant features to reduce transmission overhead; prior knowledge can assist interpretation when supported by the available evidence.

Updated observations inform subsequent scheduling decisions, connecting continuous ground monitoring with agile aerial assistance.

![Three-dimensional layered air-ground sensing network with aerial scheduling, synchronization, information fusion, and semantic exchange](assets/air-ground-collaboration.png?v=325fcb0a)

[View PDF](figures/4.pdf) · [Download editable PowerPoint](figures/4.pptx)

## Figure downloads

**Figure revision — October 21, 2026:** The challenge overview, efficient feature-extraction framework, and air-ground collaborative sensing figures have been refreshed, together with their PDF/PPTX sources and inline previews.

All 12 files from the original figure collection are included in `figures/`, with their original filenames. An additional PDF preserves the development-version conceptual overview used as the README cover. PNG previews rendered from the PDFs are provided in `assets/` for display on GitHub.

| Illustration | PDF | Editable PowerPoint |
| --- | --- | --- |
| Conceptual challenge overview (cover; development version) | [challenges-concept.pdf](figures/challenges-concept.pdf) | — |
| Overall sensing scenario | [overall.pdf](figures/overall.pdf) | [overall.pptx](figures/overall.pptx) |
| Challenges and their underlying constraints | [challenges.pdf](figures/challenges.pdf) | [challenges.pptx](figures/challenges.pptx) |
| Efficient feature extraction and integrated detection | [1.pdf](figures/1.pdf) | [1.pptx](figures/1.pptx) |
| Multimodal-assisted RF detection | [2.pdf](figures/2.pdf) | [2.pptx](figures/2.pptx) |
| Passive RF-guided ISAC sensing | [3.pdf](figures/3.pdf) | [3.pptx](figures/3.pptx) |
| Air-ground collaborative sensing network | [4.pdf](figures/4.pdf) | [4.pptx](figures/4.pptx) |

```text
Passive-Wireless-Detection/
├── README.md
├── assets/          # Seven PNG previews, including the conceptual cover
└── figures/         # Six original PDF/PPTX pairs and the conceptual cover PDF
```

Open the PDF files for detailed viewing and the PPTX files to inspect or edit the original diagrams.

## Citation

The following entry identifies this companion repository:

```bibtex
@misc{liu_passive_wireless_detection_repository,
  author       = {Liu, Zhenkun and Mu, Junsheng and Fan, Xing and Dai, Zhiyu and Zhang, Zhiyue},
  title        = {Passive Wireless Detection of Non-cooperative {UAV}: Challenges and Possible Directions},
  howpublished = {Companion repository},
  url          = {https://github.com/lzk2211/Passive-Wireless-Detection}
}
```

## Contact

Zhenkun Liu — [liuzhenkun@bupt.edu.cn](mailto:liuzhenkun@bupt.edu.cn)
