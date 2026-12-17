# Large Language Models for Decision-Making in Robotics: A Review

[![Preprint](https://img.shields.io/badge/Preprint-Preprints.org-blue)](https://www.preprints.org/manuscript/202612.1587)
[![DOI](https://img.shields.io/badge/DOI-10.20944%2Fpreprints202612.1587.v1-green)](https://doi.org/10.20944/preprints202612.1587.v1)

This repository accompanies the review paper:

**Large Language Models for Decision-Making in Robotics: A Review**

- **Authors:** Peng Xu, Su Hyun Kim, Ning Song, Jun Liu, Bin Zhang, Ruidong Ma, and Yanan Liu
- **Posted:** December 15, 2026
- **Version:** v1
- **DOI:** [10.20944/preprints202612.1587.v1](https://doi.org/10.20944/preprints202612.1587.v1)
- **Preprint:** [Read the paper on Preprints.org](https://www.preprints.org/manuscript/202612.1587)

*Note: This manuscript is a preprint and has not been peer-reviewed.*

---

## Overview

Robotic decision-making requires selecting and executing actions based on task objectives, available observations, robot capabilities, and environmental uncertainty. Large language models (LLMs) offer new capabilities for task formulation, reasoning, planning, and decision support. However, their practical value depends on how their outputs are grounded, verified, and integrated into robotic systems.

This review examines LLM-based robotic decision-making using the **partially observable Markov decision process (POMDP)** as an analytical reference for uncertainty and sequential action selection.

It provides a decision-centered perspective on how LLMs are adapted and integrated into robotic systems, how they support different planning tasks, and how their decisions are grounded, verified, and revised during execution.

## Research Scope

This review examines LLM-based robotic decision-making from three complementary perspectives.

### 1. LLM Integration and Capabilities

Explores how LLMs are adapted and integrated into robotic systems, covering five complementary themes:

- Long-Horizon Planning
- LLM-Guided Planning
- Uncertainty-Aware Planning
- Multimodal Integration
- Decentralized Planning

It also examines the capabilities of LLMs in problem formulation and reasoning.

### 2. Applications and Planning Taxonomy

Organizes existing approaches into three major planning categories according to their primary output representations and the degree of human involvement.

**Low-Level Planning**
- Direct Action Generation
- Intermediate State Prediction
- Trajectory-Based Generation

**High-Level Planning**
- Task Planning and Reasoning
- Constraint-Grounded Planning
- Structured Plan Representation

**Human-in-the-Loop Planning**
- Operator Decision Support
- Machine-Led Planning with Human Feedback
- Preference-Guided Planning

Representative approaches are compared in terms of their decision responsibilities, output representations, grounding mechanisms, execution, verification, feedback, and human decision authority.

### 3. Challenges and Future Directions

Examines seven cross-cutting challenges affecting the reliable deployment of LLM-based robotic decision-making:

- Closed-Loop Execution
- Safety Assurance
- Performance Measurement
- Grounding and System Interfaces
- Shared Decision-Making Authority
- Generalization and Adaptation
- Real-Time Efficiency

It also identifies four promising future research directions:

- Lifelong Learning
- Open-World Task Specification
- Embodied Reasoning
- Scalable Collective Decision-Making

## Supplementary Resources

This repository is intended to serve as a companion resource for researchers and practitioners interested in LLM-based robotic decision-making.

Supplementary materials include:

- **Curated Bibliography:** Bibliographic information and links to the papers reviewed in the article.
- **Classification Matrix:** Mapping of representative approaches to the proposed planning categories and subcategories.
- **Open-Source Resources:** Links to publicly available implementations, datasets, and benchmarks associated with the reviewed studies.

Resource files will be added and updated as they are prepared and verified. Please refer to the original publications for detailed descriptions, implementations, and experimental results.

## Citation

When citing this review, please use the following reference:

Xu, P., Kim, S. H., Song, N., Liu, J., Zhang, B., Ma, R., & Liu, Y. (2026). *Large Language Models for Decision-Making in Robotics: A Review*. Preprints.org.

https://doi.org/10.20944/preprints202612.1587.v1

## Feedback and Contributions

Suggestions for correcting bibliographic information, updating resource links, or improving the classification are welcome.

Please use the [GitHub Issues](https://github.com/Peng0618/LLM-for-Decision-Making-in-Robotics-Survey/issues) page to report errors or suggest additions.

## Disclaimer

The classification presented in this repository reflects the authors' interpretation of the reviewed literature. Some approaches may span multiple categories or involve several complementary techniques.

This repository is intended to supplement the review paper and does not replace the original publications or their associated research materials.
