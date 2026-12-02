---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: /Users/yinnnyou/workspace/ICSE_NIER_2026/sample-sigconf.tex (camera-ready source).
Licence: CC BY 4.0, as stated on the paper's page in the ACM Digital Library.
{% endcomment %}

To guarantee interpretability and reproducibility, explainable AI (XAI) pipelines keep checkpoints, embeddings, logs, and attribution maps, which record how much each part of the input contributed to a prediction; these artifacts often overlap in informational content and increase storage, computation, and maintenance costs.
This paper defines a redundancy cost for each artifact and proposes a reference architecture that promotes, demotes, or retires artifacts according to that cost; in a simplified worked example with five artifacts and assumed storage prices, pruning two artifacts and demoting one can save 948 kWh and $2,760 over six months.
The figure below shows the control loop of the architecture.
{: .lead}

<figure>
<a href="../../assets/img/publications/redundancy-explainability/control-loop.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/redundancy-explainability/control-loop.jpg" alt="Diagram of the AIOps lifecycle with the four components of the redundancy cost control loop, and a flowchart of the loop"></a>
<figcaption>Left: the six stages of the AIOps (AI for IT operations) lifecycle in red boxes, in order along the red arrows: the top row from left to right, then the bottom row from right to left.
In the blue area are the four components of the redundancy cost control loop, each joined by a vertical line to one or more stages.
Right: the steps of the loop for one explanation artifact, from top to bottom: the artifact is captured, the Attribution Analyzer computes its explanatory value E<sub>v</sub>, the Cost Calculator computes its redundancy cost C<sub>r,i</sub>, the Metrics Logger records them, and the policy is evaluated.
If C<sub>r,i</sub> is above a threshold and E<sub>v</sub> is below a minimum (Yes), the Lifecycle Manager is triggered to promote, demote, or retire the artifact; otherwise (No), the flow ends.</figcaption>
</figure>

## The problem

Explainability is increasingly essential in AI-intensive systems, particularly in high-stakes domains such as healthcare, finance, and autonomous driving.
Regulatory mandates, including the EU AI Act and the "right to explanation" of the GDPR, require that AI predictions be interpretable as well as accurate.
To ensure reproducibility and compliance, systems often preserve explanation artifacts, such as intermediate models, checkpoints, attribution maps, and logs, without assessing their actual utility.
These artifacts frequently overlap in informational content, yet they persist across the system lifecycle and consume storage, compute, and maintenance resources.

The paper defines redundancy as the accumulation of artifacts that are preserved to guarantee interpretability and reproducibility but are not consistently required for downstream decision-making or regulatory validation.
Current architectures treat explanations as static outputs rather than dynamically governed resources, and redundancy is handled as a performance issue.
The paper argues that redundancy is not an isolated concern but "the operational shadow of explainability": the artifacts that make a system explainable bring a hidden operational burden.
It proposes a trade-off principle that makes redundancy-aware explainability a first-class concern of the system architecture.
This principle frames explainability, redundancy, and sustainability as interdependent software quality attributes, and it annotates artifacts with both explanatory value and redundancy cost, which enables lifecycle controls such as promotion, demotion, and retirement.

## The redundancy cost

The redundancy cost of artifact *i* is

<p class="formula">C<sub>r,i</sub> = U<sub>i</sub> &times; (&alpha; S<sub>i</sub> + &beta; R<sub>i</sub> + &gamma; M<sub>i</sub>)</p>

U<sub>i</sub> = 1 &minus; E<sub>v,i</sub> is the under-utilization factor, derived from the explanatory value E<sub>v,i</sub> of the artifact, a normalized score that an explanation evaluation metric, such as the RCAP score used in the prototype below, gives the artifact.
S<sub>i</sub>, R<sub>i</sub>, and M<sub>i</sub> are the storage, retrieval or compute, and maintenance burdens, each normalized to the range from 0 to 1.
&alpha;, &beta;, and &gamma; are weights that reflect organizational priorities and sum to 1.

The storage burden reflects the size of an artifact and the cost of keeping it across storage tiers (hot, warm, and cold) and replicas; the cost and energy per TB-month differ across the tiers, and the paper normalizes the burden to a unit cost, such as dollars or kWh per TB-month.
The paper's example: a 2 TB dataset of saliency maps, the attribution maps of images, stored in a hot tier with three replicas occupies 6 TB; at 8 kWh and $20 per TB-month, its monthly storage burden is 48 kWh and $120.
The retrieval burden is the cost of accessing or computing an artifact.
The maintenance burden is the overhead of keeping an artifact linked to its provenance, the lineage records of how it was produced; it is measured, for example, by the number of upstream and downstream links of the artifact in its dependency graph.

Algorithm 1 of the paper sums the per-artifact costs into a redundancy profile of a dataset: a simple sum, a sum over time windows, a usage-weighted sum, and a breakdown by storage tier.
The principle is that artifacts with high explanatory value should be promoted, while redundant artifacts with low utility should be demoted or retired.
The profile supports three kinds of lifecycle control:

- Promotion or demotion: high-value artifacts stay in hot storage, and medium-value ones move to warm or cold tiers.
- Pruning: artifacts with low explanatory value but high redundancy cost are retired.
- Policy enforcement: the aggregated costs guide budget thresholds, so that datasets remain sustainable while staying interpretable and reproducible.

## A worked example

The paper works through five artifacts, A1 to A5, with the weights &alpha; = 0.5, &beta; = 0.3, and &gamma; = 0.2 and a six-month observation window.

| Artifact | Storage tier | Explanatory value E<sub>v</sub> | Redundancy cost C<sub>r,i</sub> | Decision |
|---|---|---|---|---|
| A1 | Hot | 0.82 | 0.092 | Keep |
| A2 | Hot | 0.28 | 0.490 | Prune |
| A3 | Warm | 0.55 | 0.180 | Demote to the cold tier |
| A4 | Hot | 0.12 | 0.686 | Prune |
| A5 | Cold | 0.70 | 0.095 | Keep |

The dataset aggregate, the sum of the five redundancy costs, is 1.542, of which 1.268 comes from the three artifacts in the hot tier; the paper identifies A2 and A4, the two artifacts with the highest cost, as hotspots.
For the savings, the paper takes the sizes of A2, A3, and A4 (4, 2, and 3 TB) and assumes the cost of each tier: 8 kWh and $20 per TB-month for the hot tier with three replicas, 4 kWh and $10 for the warm tier with six replicas, and 1 kWh and $2 for the cold tier with one replica.
With these assumptions, these decisions can save 948 kWh and $2,760 over six months.

## The reference architecture

The architecture has four components, each implemented as an independent service and mapped onto the AIOps lifecycle.
The AIOps lifecycle has six stages: data collection, in which telemetry is collected from the AI system; metrics aggregation; analysis and inference; policy and decision; automated response; and continuous learning.
These are the red boxes in the figure above.

- The Metrics Logger records metrics about explanation artifacts.
  Each artifact is annotated with its model version, its type (the explanation method that produced it, such as SHAP or Grad-CAM), and its resource footprint.
- The Attribution Analyzer computes the explanatory value E<sub>v,i</sub> of each artifact.
- The Cost Calculator derives the redundancy cost C<sub>r,i</sub> of each artifact.
- The Lifecycle Manager evaluates these metrics against declarative lifecycle policies, such as thresholds for pruning or demotion.
  The policies are written in YAML and version-controlled for audit.

When a policy condition is met, the Lifecycle Manager starts automated actions through tools such as MLflow, a framework that keeps an audit trail of artifacts, metrics, and lifecycle events, and MLXOps (machine learning and explainability operations) pipelines.
These actions prune, archive, or reclassify artifacts without human intervention.
Each action is tied to metric triggers and logged for traceability.

As a prototype, the paper registers the RCAP scores, used as the explanatory value, and the redundancy cost scores in MLflow for visualization.
The model is an image classification model trained on the HyperKvasir dataset of 2,128 images.
RCAP is an evaluation metric for saliency map explanations, defined in Guided AbsoluteGrad; a higher score is better.
The storage, retrieval, and maintenance burdens are 0.6, 0.4, and 0.3, with the weights &alpha; = 0.5, &beta; = 0.3, and &gamma; = 0.2.
The figure below shows the two metrics in MLflow.

<figure>
<a href="../../assets/img/publications/redundancy-explainability/mlflow.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/redundancy-explainability/mlflow.jpg" alt="Two line charts in MLflow: the RCAP scores and the redundancy cost scores"></a>
<figcaption>The two charts of the prototype, cropped from the paper's screenshot of the MLflow run page; the horizontal axis is labeled Step.
Left: the RCAP scores, from 0 to about 0.4.
Right: the redundancy cost scores, from about 0.29 to 0.48; this vertical axis does not start at 0.
The text under each chart is the legend of MLflow: the run name, Explainability Metric (RCAP) vs Redundancy Cost, followed by the metric.</figcaption>
</figure>

The prototype shows that the two metrics can be registered and plotted in MLflow.
The paper summarizes that the architecture embeds redundancy-aware explainability into every stage of the AIOps lifecycle and turns explanation artifacts from passive byproducts into actively managed system resources.

## Roadmap

The paper's roadmap for software engineering research highlights two aspects.
The first is integration into software engineering processes: how redundancy costs influence architectural decisions, CI/CD pipelines, and regression testing for AI-intensive systems, with promotion, demotion, and pruning modeled as first-class process activities.
The second is how redundancy-aware explainability aligns with legal, ethical, and organizational requirements: for instance, pruning redundant artifacts must not compromise the requirements for explainability and reproducibility.

## Related work of mine

- RCAP, the explanatory value used in the prototype, is the evaluation metric defined in [Guided AbsoluteGrad](../guided-absolutegrad/) (Canadian AI 2024).
- The paper names the consistency metrics of [the XAI process paper](../xai-process/) (IEEE Big Data 2022) as another measure of explanatory value.
- The paper cites [MLXOps4Medic](../mlxops4medic/) (IEEE Access 2025) as the study that orchestrates explanation generation and explanation evaluation as a unified pipeline.

## Citation

<details markdown="1">
<summary>BibTeX</summary>

```bibtex
@inproceedings{liu2026redundancy,
  author    = {Liu, Yan and Huang, Jun and Hamou-Lhadj, Abdelwahab and Li, Zheng},
  title     = {Redundancy as the Shadow of Explainability: A Trade-Off Principle for AI-Intensive Systems},
  booktitle = {Proceedings of the IEEE/ACM 48th International Conference on Software Engineering},
  series    = {ICSE-NIER '26},
  pages     = {151--155},
  year      = {2026},
  publisher = {Association for Computing Machinery},
  address   = {New York, NY, USA},
  doi       = {10.1145/3786582.3786829}
}
```

</details>

Figures are from the paper and are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); some are cropped.
Click a figure to open it at full size.
{: .note}
