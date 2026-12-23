---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: /Users/yinnnyou/workspace/data_provenance_paper (main.tex and sections/, accepted manuscript).
Figure rights: the licence to publish with Springer Nature lets the author reuse graphic elements
created by the author in other works created by them.
{% endcomment %}

PROV-MLXOps is a framework for governing the development and deployment of AI models and of the methods that explain them: it sets out 11 AI governance principles and a data provenance network that records which users and activities produced which artifacts.
In the case study, the provenance network recorded for two training workflows, from adding the users to releasing the model services, has 68 nodes and 123 relationships; ChatGPT-5 answers natural language queries over it in 1.52 seconds on average, and one query reveals that a recorded regulatory compliance check does not specify which regulations were satisfied.
The figure below shows the 11 principles and the two sections of the provenance network.
{: .lead}

<figure>
<a href="../../assets/img/publications/prov-mlxops/governance.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/prov-mlxops/governance.jpg" alt="Diagram of the 11 AI governance principles in three categories and of the metadata and components of the provenance network"></a>
<figcaption>Left half: the 11 principles (P<sub>1</sub> to P<sub>11</sub>) in three categories: auditability, regulation compliance, and explainability; auditability and explainability together give accountability.
Right half: the provenance network, with the metadata it records (S<sub>1</sub>) and the components that create and use it (S<sub>2</sub>).
The dark arrows point from the components to the metadata, and from the metadata to the regulation compliance and explainability principles.
The orange boxes are the components and metadata related to AI governance.
The arrows at the left edge point to the architecture of the machine learning and explainability operations (MLXOps) system, which is cut from this view.</figcaption>
</figure>

## The problem

MLOps is the tooling that runs the training, deployment, and monitoring of models; with explainable AI (XAI) added, it becomes machine learning and explainability operations (MLXOps).
Research on MLOps has shifted from team-level development activities to organization-level operations, because of concerns about the trustworthiness, fairness, and accountability of AI.
These concerns stimulate research on AI governance, which lacks a practical framework.
The paper notes that AI governance has no agreed definition; one review it cites describes it through four themes: the technology of data governance, the actors and roles involved, the regulations of laws and standards, and human oversight.
The paper names three challenges: the dataflow and the system process are opaque; the AI lifecycle is heterogeneous, with federated, loosely coupled workflows in distributed environments that are difficult to audit; and integrating XAI adds complexity.

The paper gives an example from medical AI.
Once performance drift is detected in clinical workplaces, a series of operations needs to be taken on the development side: retraining, possible fine-tuning by AI engineers, model re-evaluation, and a release decision by organizational stakeholders.
Such a workflow spans multiple systems and involves multiple parties, and it requires an AI governance solution at the MLOps level.

Data provenance is widely adopted in AI systems to introduce explainability, traceability, reproducibility, and accountability.
To the authors' best knowledge, no existing research or framework uses a data provenance network to establish AI governance within MLXOps systems.

## Who is governed

The framework design starts by declaring the target users and their actions.
In the framework, datasets, AI models, XAI methods, and their evaluations each run as a service, and each service is registered with a coordination service.
The development team consists of data engineers, domain experts, and AI engineers.
Data engineers and domain experts collect data, and data engineers implement and register a dataset service; a description of the dataset and a license of the terms of use are required before registration.
AI engineers implement and register the services for AI models, XAI methods, and their evaluations, and define the workflows that run experiments with them.
Each workflow is represented by a single task sheet or by a pipeline sheet that combines several task sheets.
When XAI services are available, domain experts can help debug the AI models by giving feedback based on the explanations.
The figure below shows the actions of the development team.

<figure>
<a href="../../assets/img/publications/prov-mlxops/development.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/prov-mlxops/development.jpg" alt="Diagram of the development team and its actions, from dataset development to workflow execution"></a>
<figcaption>The development side.
Left: the three kinds of users.
Middle: dataset development (top), registration of the services (center), and AI model and XAI development (bottom).
Right: the four tasks of a workflow: AI model training, AI model evaluation, XAI execution, and XAI evaluation.
Top left: the arrow for a new development or revision request.
The green arrow at the right edge and the blue line that runs from the AI engineers along the bottom lead to the workflow query on the operation side, in the next figure.</figcaption>
</figure>

The operation team consists of DevOps engineers and organizational stakeholders.
After the workflows are executed, the organizational stakeholders decide whether to release a service, using workflow queries and a regulatory compliance check.
After release, the operations are periodic performance monitoring and regulatory compliance checks; workflow verification, reproduction, and version control; and user identity management.
Any operation is bundled with the signature of the user who performs it, which ensures accountability.
The figure below shows the actions of the operation team.

<figure class="narrow">
<a href="../../assets/img/publications/prov-mlxops/operations.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/prov-mlxops/operations.jpg" alt="Diagram of the operation team and its actions, from release decision-making to operations"></a>
<figcaption>The operation side.
Bottom: the release decision, made with workflow queries and a regulatory compliance check.
Top: the service release and the operations after it.
Right: the two kinds of users.
Top right: the arrow for a request for artifact revision.
The green arrow and the blue line at the left edge come from the development side in the figure above: from the four tasks of a workflow and from the AI engineers.</figcaption>
</figure>

## Eleven principles and a provenance network

The 11 principles, in the left half of the first figure, are in three categories.

- Auditability: the metadata of each entity (an input or output of an activity), activity (an action in the system), and agent (an actor, such as a user) is logged (P<sub>1</sub>); the workflow is traceable (P<sub>2</sub>) and observable (P<sub>3</sub>); its integrity can be verified (P<sub>4</sub>) and it can be reproduced (P<sub>5</sub>).
- Explainability: model explainability (P<sub>6</sub>) is the application of XAI to model predictions, and workflow explainability (P<sub>7</sub>) explains the model in terms of its workflow provenance.
- Regulation compliance: system and security checks (P<sub>8</sub>), privacy assurance (P<sub>9</sub>), and the legal (P<sub>10</sub>) and ethical (P<sub>11</sub>) considerations of the terms of use.

The provenance network has two sections, in the right half of the first figure: network metadata (S<sub>1</sub>) and network components (S<sub>2</sub>).
The network metadata section defines the elements of the network: the users and their actions become provenance agents and activities, and the inputs and outputs of the activities, such as workflow definitions, configurations, and resulting artifacts, become provenance entities.
All activities are associated with the users who perform them.
The figure below draws the provenance network model in PROV-DM, the provenance data model, which tracks the origin and the activities of a data flow with three kinds of elements on a graph: entities, agents, and activities.

<figure>
<a href="../../assets/img/publications/prov-mlxops/model.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/prov-mlxops/model.jpg" alt="Graph of the provenance network model with activities, agents, entities, and the relations between them"></a>
<figcaption>The provenance network model.
This diagram is dense: click it to open it at full size.
Squares are activities, diamonds are agents, and circles are entities (legend at the top left); the blue labels are PROV-DM relations.
Top row: the operations, such as user management, regulation compliance check, service release, and performance monitoring, with the organizational stakeholder and the DevOps engineer.
Left: the engineers and domain experts, service registration, and the AI services.
Center, bottom, and right: sheet and configuration definitions, and the pipeline and task sheets, executions, and execution results.
Orange nodes are related to operations and purple nodes to development; the green diamonds are human agents, and the red diamond is a digital agent, the AI services.</figcaption>
</figure>

The network component section contains the components that create, modify, and use the network.
A unified logger tracks all network metadata.
A data encryptor and decryptor are applied automatically while the network is created and expanded.
A workflow verifier checks integrity on the organization side.
A workflow query interpreter uses a graph query engine, such as Neo4j, or a large language model, such as ChatGPT, to explain workflows.

PROV-MLXOps is built on [MLXOps4Medic](../mlxops4medic/), whose provenance network covers only the development metadata of AI and XAI artifacts.
This paper extends that network by recording the provenance of user operations and by using queries to audit the workflow.

## Case study

The case study applies a prototype implementation of the framework and focuses on queries over the recorded provenance network.
Two workflows train the EfficientNetV2S model for skin cancer classification on the ISIC dataset, one with the CutMix image augmentation technique and one with PuzzleMix.
An organizational stakeholder adds five users: two AI engineers, a data engineer, a domain expert, and a DevOps engineer.
The engineers register the services, define the configurations, and execute the two pipelines.
The XAI service is Guided AbsoluteGrad, which explains a prediction with a saliency map, a heat map that highlights the pixels according to their contribution to the prediction, and the XAI evaluation service is the RCAP metric, which evaluates the visual clarity and the localization of the explanations.
A second organizational stakeholder then performs a regulatory compliance check, but commits it for both pipelines with a vague comment, "Model Regulatory Compliance Check Pass Confirmed."
Finally, the DevOps engineer releases the AI model services.

The provenance network is collected while these operations are performed.
It has 68 nodes, including 34 activities and seven users, and 123 relationships.
The network can be exported and imported into the Neo4j graph database, where it can be traced and observed, as in the figure below.

<figure>
<a href="../../assets/img/publications/prov-mlxops/neo4j.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/prov-mlxops/neo4j.jpg" alt="Graph view of the provenance network of the case study in the Neo4j interface"></a>
<figcaption>The provenance network of the case study in the Neo4j interface.
Each dot is a node and each line is a relationship; the counts at the top right are 68 nodes and 123 relationships.
The legend on the right gives the color and the number of each kind of node: 34 activities (orange), five configurations (light purple), five services (brown), two pipeline execution results (pink), two pipeline sheets (violet), eight task execution results (pale orange), five task sheets (teal), and seven users (green).</figcaption>
</figure>

The first organizational stakeholder then queries the network to verify the workflows.
For the queries, the network is exported to JSON and given to a ChatGPT-5 agent, which is then asked in natural language.
An initial prompt instructs the agent to analyze the network and to return answers with provenance information.
The paper lists three example queries; their average response time is 1.52 seconds.

| Query | Answer |
|---|---|
| Does the datasource comply with the regulations? | No, because the compliance records do not specify which regulations were satisfied. |
| Which augmentation is better regarding accuracy and RCAP scores? | PuzzleMix, with accuracy 0.9232 and RCAP 0.6087, against 0.9032 and 0.4812 for CutMix. |
| Who is responsible for the poor XAI evaluation result in 'e9afdb6e'? (This is the RCAP result of the CutMix pipeline.) | Five users: the AI engineer who executed the evaluation, the AI engineer who registered the XAI and RCAP services, the data engineer who defined the dataset configurations, the organizational stakeholder who confirmed compliance, and the DevOps engineer who released the service. |

Each answer comes with provenance evidence chains, which name the records in the network that support it.
The first query reveals that the second organizational stakeholder's compliance check passed both pipelines without specifying which regulations were satisfied.
The paper concludes that the logged and traceable network provides sufficient information to construct evidence chains, and that these support regulatory compliance checks and workflow explainability through natural language queries.
It notes that the provenance network does not implement the regulations; it provides a way to trace and verify the actions of compliance checks.

For future work, the paper states that the efficiency, accuracy, and robustness of queries over a large-scale provenance network need to be validated.

## Related work of mine

- The framework is built on [MLXOps4Medic](../mlxops4medic/) (IEEE Access 2025), which provides its infrastructure and its software development kit (SDK).
- The XAI service and the XAI evaluation service of the case study are the method and the RCAP metric of [Guided AbsoluteGrad](../guided-absolutegrad/) (Canadian AI 2024).
- The paper opens with the shift from team-level development to organization-level operations and cites [the COMPSAC 2023 paper](../xai-rai-connector/) for it.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@inproceedings{huang2025provmlxops,
  author    = {Huang, Jun and Liu, Yan},
  title     = {PROV-MLXOps: Towards Provenance-Based Machine Learning and Explainability Operations},
  booktitle = {Service-Oriented Computing -- ICSOC 2025 Workshops},
  series    = {Lecture Notes in Computer Science},
  volume    = {16441},
  pages     = {164--176},
  publisher = {Springer},
  address   = {Singapore},
  year      = {2027},
  note      = {2nd International Workshop on Service-Oriented Computing for AI Applications (SOC4AI 2025)},
  doi       = {10.1007/978-981-92-1766-3_14}
}
```

</details>

Figures are from the paper and were created by the authors; some are cropped.
The license to publish with Springer Nature lets the authors reuse the graphic elements they created in presentations and other works created by them.
Click a figure to open it at full size.
{: .note}
