---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: the published paper (PDF in Zotero, item NK49JQAQ).
Figures: cut from the published PDF. IEEE holds the copyright; each caption carries "(c) 2024 IEEE".
{% endcomment %}

This paper designs an explainable AI (XAI) service, built from microservices with open APIs, that explains the predictions of cloud AI services without access to the structure of their models, evaluates the explanations with a consistency metric, and records the provenance of each operation so that it can be reproduced.
On the vision services of three cloud platforms, training the models with two data augmentation techniques improves the overall F1 score by 0.11 and 0.13, and improves the XAI consistency values, for which lower is better, by 12.79 and 14.10.
The figure below shows how the service explains a cloud model.
{: .lead}

<figure>
<a href="../../assets/img/publications/xai-service/workflow.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-service/workflow.jpg" alt="Workflow from input images through an approximation model, saliency maps, and masked images to a black-box cloud model, which predicts on both the original and the masked images"></a>
<figcaption>The explaining operations of the service.
Left to middle: an approximation model, a pre-trained ResNet or DenseNet that stands in for the cloud model, and an XAI method such as Grad-CAM produce a saliency map for each input image, which highlights the image areas that influence the prediction; the saliency map is overlaid on the image to give a masked image.
Right: the black-box cloud model predicts on the original image (red arrows) and on the masked image (blue arrows).
The box above the model holds the prediction for the original image, and the box below it the prediction for the masked image, which the figure calls the integrated dataset.
The evaluation operations, which calculate the difference between the two predictions, are cut from this view.
&copy; 2024 IEEE.</figcaption>
</figure>

## The problem

Major cloud providers offer AI as a service, and customers develop and deploy AI models on their platforms.
These services encapsulate the models behind RESTful APIs, so the internal structure of a model cannot be revealed.
Existing XAI techniques are often tailored to specific types of models or cases, and most packaged XAI frameworks are not explicitly compatible with cloud AI services.
The activities of an XAI process also need to be traceable and reproducible.

## How a cloud model is explained

The paper puts an approximation model in place of the black-box cloud model: a pre-trained deep learning model, ResNet or DenseNet, whose structure is accessible.
For computer vision, such established models can serve as approximations, and XAI methods for them are widely available.
The figure above shows the steps up to the two predictions.
A model-specific XAI method needs access to the structure of the model, so it runs on the approximation model and generates a saliency map for each image; a saliency map highlights the areas of an image that influence the prediction.
The original image overlaid with the saliency map gives a masked image that shows only the important features.
Both the original and the masked image are submitted to the cloud AI service, and the two sets of predictions are compared.
The prediction change, the difference between the two predictions relative to the prediction on the original image, quantifies the impact of the features.
The XAI consistency of a method, which the paper also calls its stability, is the mean distance between the prediction changes of pairs of images; lower values are better.

## The architecture

The reference architecture has four layers: the user interface, the coordination center, the core microservices, and the data persistence.
The APIs follow the OpenAPI 3.0 standard.

- The coordination center manages the microservices and the XAI tasks.
  A user submits a task sheet with the task type, the microservices, the dataset, and the parameters, and a pipeline sequences task sheets.
- The data processing microservice takes uploaded data, assembles datasets, and applies data augmentation.
- The AI model microservice connects to the AI services of cloud platforms through their APIs, and also integrates pre-trained models provided by users.
- The XAI method microservice provides the explanations.
- The evaluation microservice, task evaluation in the figure, assesses the AI models and the XAI methods.

The figure below shows the services of the architecture and their endpoints; it also has a data provenance service, which collects the provenance data described below, and a system evaluation service.

<figure>
<a href="../../assets/img/publications/xai-service/architecture.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-service/architecture.jpg" alt="Reference architecture with the coordination center on top of six services and their endpoints"></a>
<figcaption>The reference architecture.
This diagram is dense: click it to open it at full size.
The four layers named in the text run from top to bottom: the user interface, the coordination center, the services, and their cloud storage.
Top: the RESTful API for users and the web portal, connected to the coordination center.
Bottom, from left to right: the services for data processing, AI models, XAI methods, task evaluation, data provenance, and system evaluation, each with its endpoints.
Every service except the AI models service has its own cloud storage at the bottom of its box; the AI models service holds the external APIs of Google Cloud, AWS, and Azure and the pre-trained models.
&copy; 2024 IEEE.</figcaption>
</figure>

The service collects provenance data from its operations as a graph.
The nodes are the microservices, the task sheets, the pipelines, and their executions, and the edges are the relationships between them.
With these data, the provenance of two pipelines can be compared, and a pipeline can be run again from its recorded configuration.

## Results

The paper runs four scenarios, which use the ImageNet dataset and the vision services of Azure Cognitive Services, Google Vertex AI, and Amazon Rekognition.
The explanations come from five methods based on class activation mapping (CAM), which are model-specific: they need access to the parameters or the layer contents of a convolutional neural network to compute the saliency map.
The five are Grad-CAM, Grad-CAM++, EigenCAM, LayerCAM, and XGrad-CAM.
ResNet is chosen as the approximation model, because it gives lower mean prediction change values than DenseNet.

### Consistency of the XAI methods (scenario 1)

Grad-CAM++ and LayerCAM have the best consistency values of the five methods.
EigenCAM has the worst: for 64.7% of the data, its prediction change exceeds half of the original prediction; this comes from the distribution of the prediction changes, a figure of the paper that is not shown here.
The top row of the figure in scenario 3 shows the consistency values of this scenario.
The paper concludes that the explanations of EigenCAM do not accurately reflect the model's predictions.

### Data augmentation and model performance (scenario 2)

The paper trains the image classification models of the three cloud services, which accept user-provided datasets, on ImageNet without data augmentation and with two augmentation techniques: CutMix, which blends images patch-wise, and PuzzleMix, which rearranges patches from multiple images.
Data augmentation reduces precision only for the Azure service, whose precision is already high without it.
In all other cases, both techniques improve precision, recall, and F1 score; the overall F1 score improves by 0.11 and 0.13.
The paper concludes that data augmentation, without expanding the training dataset, reduces the rate of false negatives and improves the F1 score across the three services.

### Data augmentation and explanations (scenario 3)

With CutMix and PuzzleMix, the prediction change values are smaller than with the original dataset, and the XAI methods have better consistency.
Compared with the original dataset, the XAI consistency values, on the 0 to 100 scale of the figure below, improve by 12.79 with CutMix and by 14.10 with PuzzleMix.
The paper concludes that data augmentation can enhance the explanations of cloud AI services without altering the model's structure, and that traditional performance metrics alone may understate its benefit.
The figure below shows the consistency values of the five methods on each service, without and with data augmentation.

<figure>
<a href="../../assets/img/publications/xai-service/consistency.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-service/consistency.jpg" alt="Nine violin plots of the XAI consistency of five CAM-based methods on three cloud services, without and with data augmentation"></a>
<figcaption>XAI consistency of the five methods; lower values are better.
This figure is dense: click it to open it at full size.
Columns, from left to right: Azure Cognitive Service, Google Vertex AI, and Amazon Rekognition.
Rows, from top to bottom: no augmentation (the results of scenario 1), CutMix, and PuzzleMix.
In each panel, the methods are, from left to right, Grad-CAM, Grad-CAM++, EigenCAM, LayerCAM, and XGrad-CAM, and the vertical axis runs from 0 to 100.
The light orange shape shows the distribution of the distance values that the consistency metric averages, one for each pair of explanations.
According to the paper's text, the dark bar spans the first to the third quartile, and the red line and its number mark the median.
&copy; 2024 IEEE.</figcaption>
</figure>

### Reproduction (scenario 4)

Four cases show the provenance of an XAI pipeline: a reference pipeline that uses ResNet, the Azure service, and Grad-CAM; the reference pipeline with the approximation model changed from ResNet to DenseNet; the reference pipeline with CutMix data augmentation applied; and the CutMix pipeline with LayerCAM instead of Grad-CAM.
In the provenance graph, the changed node and the nodes affected by the change are marked, and each variation results in a new pipeline graph.
The paper concludes that the provenance of the pipelines makes the XAI processes reproducible by running their recorded configuration again.

### Evaluation of the service

The paper measures the energy that each microservice uses per data sample.
LayerCAM has the lowest computational overhead of the XAI methods, 17.37 &times; 10<sup>&minus;6</sup> kWh, and EigenCAM the highest, 230.74 &times; 10<sup>&minus;6</sup> kWh.
The paper notes that LayerCAM might be better suited for systems with limited compute resources, and that EigenCAM, which uses the most, also performs worst in the prediction change and stability tests.
To show that methods from other XAI frameworks can be integrated into the service, the paper runs Grad-CAM on 10,000 ImageNet images with the ResNet model both through the service and as the standalone algorithm of the OmniXAI framework; the two distributions of the prediction confidence changes are consistent.

## Related work of mine

- The consistency metric that the evaluation microservice implements is defined in [the XAI process paper](../xai-process/) (IEEE Big Data 2022).
- The paper cites [the COMPSAC 2023 paper](../xai-rai-connector/) for the governance pattern that links team-level XAI practices with organization-level ethical standards.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@article{wang2024openapi,
  author  = {Wang, Zerui and Liu, Yan and Huang, Jun},
  title   = {An Open API Architecture to Discover the Trustworthy Explanation of Cloud AI Services},
  journal = {IEEE Transactions on Cloud Computing},
  volume  = {12},
  pages   = {762--776},
  year    = {2024},
  doi     = {10.1109/TCC.2024.3398609}
}
```

</details>

Figures are from the paper, &copy; 2024 IEEE, and are reused here by the authors.
Click a figure to open it at full size.
{: .note}
