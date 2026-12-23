---
layout: publication
---

{% comment %}
Reading order used on every detail page:
1. A lead of two or three sentences, before any figure: what the paper does and its main result.
2. Each figure comes directly after the paragraph that introduces it, never before it.
3. Each caption says how to read the figure (what is where), following the figure's real layout.
4. A figure is cropped to the part the text talks about; a dense figure links to its full-size file.
5. A term from the field is explained in plain words where it first appears.
{% endcomment %}

MLXOps4Medic is a framework that runs the four steps of developing a medical imaging AI model as one managed workflow: training the model, evaluating it, generating explanations of its predictions, and evaluating those explanations.
In the paper's first case study, the framework automates 7,992 of 11,016 operations (about 72.55%), and in a separate test outside the medical domain, it executes a training task in 36.14% less time than MLflow, a well-established framework for machine learning operations.
The figure below shows the four steps as two pipelines.
{: .lead}

<figure>
<a href="../../assets/img/publications/mlxops4medic/pipelines.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/mlxops4medic/pipelines.jpg" alt="Diagram of the training-and-model-evaluation pipeline and the XAI-and-XAI-evaluation pipeline"></a>
<figcaption>Left: train the model (1), then evaluate it (2a).
Right: generate explanations (2b), then evaluate them (3).
The dataset service is in the middle.
The light blue boxes are the operations that the framework carries out automatically: those with a bold blue outline get the task parameters and configuration from the coordination service, which is not drawn, and the others get the dataset, the trained model, or the XAI result along the arrows.
Each arrow has the color of the step it feeds.</figcaption>
</figure>

## The problem

In the medical domain, explanations of a model's predictions are vital.
They help engineers understand a model's decisions during development, can serve as a metric when models are evaluated, and help end-users understand a prediction and trust the model in their clinical decisions.
Explainable AI (XAI) is the set of techniques that produce such explanations; for an image, the explanation is usually a saliency map, a heat map that marks the regions the model relied on.

MLOps (machine learning operations) is the set of techniques and workflows that automate the development, evaluation, and deployment of models and that trace and monitor them in operation.
Research on MLOps in the medical domain is at an early stage and does not yet consider the importance of XAI.
With XAI, it is common to use several explanation methods and to run evaluation experiments to find the best form of explanation.
How to integrate XAI into MLOps with minimal operational overhead is the question this paper addresses.

## How the framework works

MLXOps4Medic is built on a microservices architecture: datasets, AI models, model evaluation, XAI methods, and XAI evaluation each run as a service.
A task sheet contains the resources and parameters of one task, and a pipeline chains tasks together.
A coordination service orchestrates them.
For each task, the framework fetches what the task needs: the parameters and configuration from the coordination service, the code that loads the dataset from the dataset service, the trained model from the AI model service, and the XAI results from the XAI service.
These fetches are the light blue boxes in the figure above.

The framework also records the provenance of every run, that is, which services, configurations, task sheets, and executions produced which result.
It links these records into a provenance network, so that a run can be traced and reproduced.
The full architecture is in the diagram below.

<figure>
<a href="../../assets/img/publications/mlxops4medic/overview.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/mlxops4medic/overview.jpg" alt="Full architecture diagram of the MLXOps4Medic framework"></a>
<figcaption>The full architecture.
This diagram is dense: click it to open it at full size.
Marks A to E: the dataset, AI model, model evaluation, XAI, and XAI evaluation services, each with its code, its deployed service, and its API, and the configurations of the dataset and AI model services (A3, B3, and B4).
Marks F and G: the task sheets and executions of the two pipelines.
Marks H: the components of the coordination service: the managers, the provenance network, the result processor, the collectors, and the source code event listener.
Marks I: the loop from expert evaluation to service refinement and redeployment.
The person icons are the roles, and the legend at the bottom explains the arrow colors.</figcaption>
</figure>

## Results

### Fewer manual operations (case study 1)

The first case study uses the framework to run an assessment of eight mixing augmentation methods, which create new training images by combining existing ones.
It uses four medical image datasets in which some classes have far fewer images than others (HyperKvasir, ISIC2019, NIH-CXR-LT, and MIMIC-CXR-LT).

The paper counts the light blue boxes and the numbered step boxes of the first figure as operations.
A training-and-model-evaluation pipeline has seven operations, and the framework automates five of them.
An XAI-and-XAI-evaluation pipeline has nine, and the framework automates seven.
For the 324 pipelines of the first kind and the 54 of the second, on four datasets, the paper counts 11,016 operations, of which 7,992 are automated: about 72.55%.
The framework's web portal also centralizes these operations, so that engineers do not have to log in to each of the 18 servers used.

### Less configuration and a faster training task than MLflow

This test runs one pipeline outside the medical domain: train EfficientNetV2S, an image classification network, on CIFAR-10, a public dataset of small photos in ten classes, then evaluate the model, explain it, and evaluate the explanations.
None of the existing works that the paper surveys could run such a pipeline, so the comparison uses MLflow, a well-established MLOps framework from the general domain.
The pipeline is implemented in three ways, plain code, MLXOps4Medic, and MLflow, with ten runs each, and the model performance is identical in all three.
Counted in lines of configuration, the model architecture takes 23 lines with MLXOps4Medic, against 123 in plain code (81.3% less) and 124 with MLflow, and the training process takes none, against 26 and 28.
MLXOps4Medic's training task takes 36.14% less time than the MLflow implementation and 1.93% more than plain code.

### Choosing a model with more than accuracy (case study 2)

Five well-trained models that classify skin lesions from images and tabular data (ISIC challenge data from 2018 to 2020) are evaluated on classification performance, on the uncertainty of their predictions, and on the quality of their explanations from four XAI methods: Grad-CAM, Guided AbsoluteGrad, SHAP, and LIME.
No single model is best on everything.
One model has the highest accuracy and recall and the best calibration, that is, its predicted probabilities match the actual outcomes best.
Another has the highest precision and F1 score and the lowest uncertainty measured by Monte Carlo Dropout, which keeps parts of the network randomly switched off during prediction.
Two others give better explanations than the other three.
Among the XAI methods, Guided AbsoluteGrad gives less noisy explanations, while Grad-CAM and SHAP locate the target object more precisely.
The paper recommends the model with the highest accuracy and recall and the best calibration, together with the Guided AbsoluteGrad explanation method.

### Prediction, explanation, monitoring, and reproduction (case study 3)

After training, the web portal serves predictions and explanations on demand.
In the screenshot below, a dermoscopic image (a magnified photo of a skin lesion) is classified as melanoma, class index 0, with 100% probability, and the saliency map from Guided AbsoluteGrad assigns high values to the lesion area.
The ReCover-And-Predict (RCAP) scores next to the map rate the quality of the explanation, with higher values better; the portal shows them because a flawed explanation can mislead medical workers.

<figure>
<a href="../../assets/img/publications/mlxops4medic/portal.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/mlxops4medic/portal.jpg" alt="Web portal showing a skin lesion image, the predicted class, and a saliency map with its evaluation scores"></a>
<figcaption>The web portal.
Left: the uploaded image.
Middle: the predicted class (index 0 is melanoma) and the three highest class probabilities.
Right: the saliency map and its RCAP scores: the overall score, the visual noise level (VNL), and the localization (LOC).
The form below these panels, where the image, the model, and the explanation method are chosen, is cut away.</figcaption>
</figure>

A custom evaluation task monitors a deployed model on live data.
It computes the macro-averaged accuracy per hour, and a sharp drop after the dataset is updated signals data drift: the incoming data no longer resemble the training data.
In the paper's test, the macro-averaged accuracy is 71.79% and 71.13% on two versions of the ISIC2019 validation data and falls to 50.25% on a new version in which Gaussian noise is added to 3,000 of the 6,000 images to simulate a shift in the data.

After a model is delivered, the team usually releases the GPU servers that host the services to save the budget, and the provenance network shows which services each past pipeline used and the versions of their source code.
Once those services are deployed again with the same IDs and versions, a user selects the pipeline in the provenance network and clicks Reproduce to run it again, as in the screenshot below.

<figure>
<a href="../../assets/img/publications/mlxops4medic/provenance.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/mlxops4medic/provenance.jpg" alt="Screenshot of the provenance network with one pipeline sheet selected"></a>
<figcaption>The provenance network in the web portal.
Left: the selected training-and-model-evaluation (TME) pipeline sheet (blue arrow) and the records it is linked to; the legend at the top left gives the record types, red labels on the links name the relations, and records outside this trace are faded.
Right, top: the total and average duration, CO2 emissions, and energy of its executions.
Right, bottom: its details and the Reproduce button.
The text in the panels is small: click the screenshot to open it at full size.</figcaption>
</figure>

## Related work of mine

- [Guided AbsoluteGrad](../guided-absolutegrad/) (Canadian AI 2024) introduced the explanation method behind the saliency map in the portal screenshot and the RCAP metric, which this paper uses in all three case studies and in the MLflow comparison.
- [PROV-MLXOps](../prov-mlxops/) (SOC4AI 2025) is built on this framework, which it cites as a reference framework that integrates XAI development into the AI model lifecycle, and it notes that the provenance network here records only the development metadata of AI and XAI artifacts, which is not enough to audit workflows.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@article{huang2025mlxops4medic,
  author  = {Huang, Jun and Liu, Yan},
  title   = {MLXOps4Medic: A Service Framework for Machine Learning and Explainability Operations in Medical Imaging AI Development},
  journal = {IEEE Access},
  volume  = {13},
  pages   = {158149--158169},
  year    = {2025},
  doi     = {10.1109/ACCESS.2025.3606838}
}
```

</details>

Figures are from the paper and are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the two screenshots are cropped.
Click a figure to open it at full size.
{: .note}
