---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: the published paper (PDF in Zotero, item VHHDELXN).
Figures: cut from the published PDF. IEEE holds the copyright; each caption carries "(c) 2023 IEEE".
{% endcomment %}

Ethical guidelines for AI can be hard for developers to apply in practice, and to the authors' knowledge there is no standard for implementing a multi-level governance pattern for responsible AI (RAI) with explainable AI (XAI) in machine learning operations (MLOps), which automate the building, testing, and release of models.
This paper proposes the XAI and RAI connector (XRc), a phase that links team-level governance to organization-level governance and is inserted between the machine learning (ML) pipeline phase and the deployment phase of MLOps, as the figure below shows.
The connector has five sub-phases, from identifying the model type to a decision by stakeholders at the organization level, and the paper illustrates it with a conceptual scenario on a cloud image classification service.
{: .lead}

<figure>
<a href="../../assets/img/publications/xai-rai-connector/connector.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-rai-connector/connector.jpg" alt="Diagram of the MLOps phases with the XAI and Responsible AI Connector between the ML pipeline phase and the deployment phase"></a>
<figcaption>The MLOps workflow, from bottom to top: data management, ML preparation, ML pipeline, and deployment.
The XAI and Responsible AI Connector (the gray-blue band) lies between the ML pipeline phase and the deployment phase, with its five sub-phases from left to right.
The person icons at the sides are the actors; on the right, board members, executives, and managers receive an arrow from representation and API and send an arrow to the decision process.
This diagram is dense: click it to open it at full size.
&copy; 2023 IEEE.</figcaption>
</figure>

## The problem

Around 100 AI ethics principles and guidelines have been established by governments, companies, and organizations.
They are often too general and theoretical for the people who implement AI systems.
Algorithm-level solutions, such as offering AI services only through cloud APIs to limit user access and prevent modifications, address only a subset of the principles.
An existing work, the Responsible AI Pattern Catalogue, collects design patterns that practitioners can apply to make their AI systems responsible throughout software development.
It covers the industry, organization, and team levels of governance, but it does not plan the design and development of tools that would help practitioners navigate and use it.
This paper focuses on the organization level and on connecting the organization level with the team level, using MLOps.
In the paper, the stakeholders at the organization level are board members, executives, and managers, and those at the team level are product managers, project managers, team leaders, architects, data scientists, developers, testers, and operators.

The paper first evaluates the methods that the Responsible AI Pattern Catalogue offers at the two levels, shown below.

<figure class="narrow">
<a href="../../assets/img/publications/xai-rai-connector/levels.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-rai-connector/levels.jpg" alt="Methods available at the organization level and at the team level, with the XAI and RAI connector on the line between them"></a>
<figcaption>The right half of the paper's figure; the left half shows the three levels of governance and the stakeholders listed above.
The methods currently available at the organization level (top) and at the team level (bottom), with the XAI and RAI connector on the line between the two levels.
&copy; 2023 IEEE.</figcaption>
</figure>

The paper states that the XAI and RAI connector, placed between the two levels, can further optimize the operation of these methods and support the stakeholders.
The paper also evaluates an existing examination of MLOps technologies and tools for each stage of a project pipeline and the roles involved, and identifies the absence of XAI and RAI as a weakness.

## The connector

XAI gives clear explanations of the decisions of ML models, which helps increase transparency and accountability at the team level.
RAI helps ensure that ethical considerations are taken into account throughout the MLOps pipeline, for example with policies, risk assessments, and impact evaluations.
The connector analyzes changes before they move into the application that uses the model, and it brings organization-level governance into the process.
It has five sub-phases, the five boxes in the gray-blue band of the first figure.

1. Model type identification.
   The type of the model is identified statically, from its code, architecture, and libraries, or dynamically, from its API and functions or from its performance on a known dataset.
2. XAI techniques implementation.
   AI and MLOps engineers choose and implement XAI methods for the ML algorithm and for the audience: end users need simple explanations, and regulators need explanations that show compliance with regulations and ethical standards.
3. Gathering and filtering.
   The engineers define requirements from the target audience and the model type, gather the XAI methods from the previous sub-phase, filter them against the requirements, and may combine them into a more complete explanation.
4. Representation and API.
   The explanations are presented as text, visualizations, or other forms of data, and an XAI API gives access to them; the API can be made interactive with visualizations, user input, dynamic explanations, and feedback mechanisms.
5. Decision process.
   An XAI API in the decision process can help stakeholders at the organization level decide whether to proceed with or stop an ML algorithm, based on the transparency and fairness of the model.

The paper notes that the connector may add overhead, and states that it also reduces the risk of failure in RAI and allows early detection of problems with implementing organization-level governance.

## An example scenario

The paper applies the connector to an XAI service for cloud AI, as an example conceptual scenario.
The scenario is meant to show that the connector improves the transparency and fairness of an ML model for the non-technical stakeholders at the organization level.
The connector takes a pre-trained image classification model on a cloud AI service and uses XAI methods to explain and analyze it.
In the first sub-phase, the model is identified as an image classification model.
In the second, the Grad-CAM XAI method is paired with an approximation model of the cloud AI model, such as ResNet50 in the figure, to obtain approximate explanations of the cloud AI model.
Grad-CAM produces a heat map of the image regions that a model relied on.
In the third, the explanation results are analyzed to gather and filter the information that concerns the stakeholders.
In the fourth, APIs represent this information and the XAI operations, so that in the fifth the stakeholders can decide on the deployment phase.
The figure below shows the scenario from the second sub-phase on.

<figure class="stack">
<a href="../../assets/img/publications/xai-rai-connector/scenario-1.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-rai-connector/scenario-1.jpg" alt="First half of the connector implementation: from the ML pipeline phase through the input image, the approximation model, and the XAI method to the masked image"></a>
<a href="../../assets/img/publications/xai-rai-connector/scenario-2.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-rai-connector/scenario-2.jpg" alt="Second half of the connector implementation: from the cloud AI models to the decision process and the deployment phase"></a>
<figcaption>The scenario, cut into two halves; the upper image continues in the lower one.
Upper image: the ML pipeline phase is the entry point, and under the XAI techniques implementation brace, the input image goes through the approximation model and the XAI method to a masked image.
Below these boxes are example images: a photo of a bird, a heat map, and the masked photo.
Lower image: the brace ends above the cloud AI service, whose cloud AI models receive the masked image (upper arrow) and the input image (lower arrow, the line that runs under the example images).
From the cloud AI models, an arrow leads to the model prediction difference (under gathering and filtering), from there to the results with XAI evaluation (under representation and API), and from there to the decision process, which also receives an arrow from RAI policy enforcement and leads to the deployment phase.
The model type identification sub-phase is not drawn.
&copy; 2023 IEEE.</figcaption>
</figure>

The paper concludes that the connector provides a clear connection between the two levels of governance.

## Related work of mine

- [The TCC 2024 paper](../xai-service/) (IEEE Transactions on Cloud Computing) presents an XAI service for cloud AI services that uses approximation models, and cites this paper as proposing a multi-level governance pattern that integrates team-level XAI practices with organization-level ethical standards.
- [PROV-MLXOps](../prov-mlxops/) (SOC4AI 2025) cites this paper for the shift of MLOps research from team-level development to organization-level operations.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@inproceedings{neghawi2023linking,
  author    = {Neghawi, Elie and Wang, Zerui and Huang, Jun and Liu, Yan},
  title     = {Linking Team-level and Organization-level Governance in Machine Learning Operations through Explainable AI and Responsible AI Connector},
  booktitle = {2023 IEEE 47th Annual Computers, Software, and Applications Conference (COMPSAC)},
  pages     = {1223--1230},
  year      = {2023},
  doi       = {10.1109/COMPSAC57700.2023.00185}
}
```

</details>

Figures are from the paper, &copy; 2023 IEEE, and are reused here by the authors.
Click a figure to open it at full size.
{: .note}
