---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: the published paper (PDF in Zotero, item UGMM66LD). The repository xai_process_paper holds
an earlier manuscript with another title, four methods and one case study; it is not the source.
Figures: cut from the published PDF. IEEE holds the copyright; each caption carries "(c) 2022 IEEE".
{% endcomment %}

For feature contribution explanations, which state how much each input feature contributes to a prediction, this paper defines an explainable AI (XAI) process and two metrics: explanation stability, how close the explanations of one XAI method are to each other across data sets, and explanation consistency, how close the explanations of different XAI methods are on the same data set.
It applies them to 12 XAI methods in three case studies; in the first, which explains a search ranking model on the metadata of 542,877 papers, ALE (accumulated local effects) has the most stable explanations, with a mean distance of 0.1131 against 0.1295 to 0.1508 for the other three methods, and Shapley Value and SHAP agree with ALE more than Anchor does.
The figure below shows the activities of the process.
{: .lead}

<figure>
<a href="../../assets/img/publications/xai-process/process.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/process.jpg" alt="Activity diagram of the XAI process for feature contribution explanation"></a>
<figcaption>The process starts at the black dot on the left.
Between the two black bars at the top, the upper branch (selecting and developing an XAI method) runs in parallel with the lower branch (defining explanation consistency).
Right: processing the data, executing the method, and presenting the explanation summary.
Bottom row, from right to left: the summary is unified if the raw result cannot be used with the metrics, and then its consistency is evaluated.
If the consistency level does not meet the expectation, the process starts again; otherwise it ends at the circled dot at the bottom left.
&copy; 2022 IEEE.</figcaption>
</figure>

## The problem

XAI research is still at an early stage of development.
Many XAI methods address particular questions for a specific type of model, and several methods may give diverse explanations for the same cases; it is hard to judge which explanation is reliable without evaluation.
Selecting an XAI method, developing it for the model and the data, and evaluating its explanations is therefore more than a single task: it involves a complete process.
Existing metrics for XAI methods, such as soundness, completeness, and trustworthiness, are assessed through user studies with interviews or questionnaires.
This paper presents computational metrics.

## The process

The criterion for evaluating the outcome of the process is whether it discovers the logic between a model's inputs and its outputs.
The basis of the process is a taxonomy of XAI methods, shown below.
Post-hoc methods explain a model that is not interpretable by itself, and they are either model-specific or model-agnostic.
Model-specific methods use the specific structure of an AI model.
Model-agnostic methods explain the model by its input and output and can be applied to any model.
Among them, feature masking methods remove an input feature or set it to a default value, and feature mutation methods replace feature values with other values from the data set.

<figure>
<a href="../../assets/img/publications/xai-process/taxonomy.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/taxonomy.jpg" alt="Tree diagram of the taxonomy of explainable AI methods"></a>
<figcaption>The taxonomy of XAI methods, read from left to right.
This diagram is dense: click it to open it at full size.
The two main branches are post-hoc explanation (top) and building an interpretable model (bottom).
The gray boxes and the bold lines lead to the methods selected in the paper, which have bold borders.
Of the six CAM-based methods of case study 3, the diagram shows only Grad-CAM.
&copy; 2022 IEEE.</figcaption>
</figure>

The paper describes the activities of the first figure in five steps.

1. Select XAI methods through the taxonomy.
2. Develop the selected methods: adapt the implementation to the AI model and the data set, and tune hyperparameters.
3. Define explanation consistency as the evaluation metric.
4. Process the data and execute the XAI methods.
5. Present an explanation summary, unify it to match the evaluation metrics if the raw result cannot be used with them, and evaluate its consistency.
   If the consistency level does not satisfy the expectation, the practitioner may select another XAI method and repeat the process.

## The two metrics

An explanation summary is derived from each explanation.
For an explanation that cannot be used to build a new data instance, such as an ALE or Anchor explanation, it is a feature importance order: the features ranked by their contribution values.
For an explanation that can be used to build a new data instance, such as a saliency map, which highlights the parts of an image that matter most for the prediction, it is the prediction change: the absolute difference between the model's predictions on the original image and on the image masked with the saliency map, as a percentage of the prediction on the original image.

A distance function measures the difference between two explanation summaries.
The shorter the distance, the more consistent the summaries are.

- Explanation stability measures how close the summaries of one XAI method are to each other.
  The method is applied to several data sets, and the distances between all pairs of its summaries are averaged.
- Explanation consistency measures how close the summaries of different XAI methods are on the same data set.
  For one method, the distances between its summary and the summaries of the other methods are averaged.
  In case studies 1 and 3, the paper measures it against one baseline method, the most stable one, and reports the mean distance of each other method to it.

## Results

### An academic paper ranker (case study 1)

The model is s2search, an open-source ranking model from the scientific literature search engine Semantic Scholar.
The data are the metadata of 542,877 computer science papers from arXiv, in 38 data sets by topic.
The question is the order of importance of six features: title, abstract, venue, authors, year, and number of citations.
Four model-agnostic methods are compared: ALE and Anchor are feature mutation methods, which vary feature values and observe the prediction, and Shapley Value and SHAP are feature masking methods; Shapley Value calculates the contribution of each feature, and SHAP predicts it.
The distance between two orders is the Kendall tau distance, the share of feature pairs that the two orders rank in opposite order.
The table below gives the overall order of each method, ranked by its contribution values averaged over the 38 data sets.

| Method | Feature importance order, from most to least important |
|---|---|
| ALE | abstract, title, venue, year, number of citations, authors |
| Shapley Value | abstract, title, year, venue, number of citations, authors |
| Anchor | abstract, year, title, venue, number of citations, authors |
| SHAP | abstract, title, year, venue, number of citations, authors |

All four methods rank the abstract first and the authors last.

For stability, each method gives 38 orders, one per data set, and 703 distances between them.
ALE has the lowest mean distance, 0.1131, against 0.1295 for Shapley Value, 0.1351 for SHAP, and 0.1508 for Anchor.
For consistency, ALE is the baseline, because it is the most stable.
The mean distance to ALE is 0.1614 for Shapley Value, 0.1684 for SHAP, and 0.214 for Anchor.
The paper concludes that Shapley Value and SHAP produce more consistent explanations with ALE than Anchor does.
The figure below shows the distributions of these distances.

<figure class="pair">
<div class="panels">
<a href="../../assets/img/publications/xai-process/case1-stability.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/case1-stability.jpg" alt="Violin plot of the stability distances of ALE, Shapley Value, Anchor, and SHAP"></a>
<a href="../../assets/img/publications/xai-process/case1-consistency.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/case1-consistency.jpg" alt="Violin plot of the distances between ALE and Shapley Value, Anchor, and SHAP"></a>
</div>
<figcaption>Case study 1.
Left: stability, the distribution of the 703 distances between the 38 summaries of each method.
Right: consistency, the distribution of the 38 distances, one per data set, between ALE and each other method.
The two panels have different vertical scales.
Each blue shape shows the distribution of the distances and is wider where more distances lie; the green line and the number next to it give the mean.
&copy; 2022 IEEE.</figcaption>
</figure>

### A code vulnerability classifier (case study 2)

The model is XLNet, a natural language processing model, fine-tuned to classify code files, vulnerable and non-vulnerable, by their Common Weakness Enumeration (CWE) label, which names a type of software weakness.
The data are two code vulnerability data sets for Java, the OWASP Benchmark and the Juliet test suite, which contain method-level code files labeled with CWE types.
Labels with less than 10% of the files are combined, which gives four labels for each data set.
A code file has three features: comments, code body, and import packages.
In the Juliet test cases, the description comments name the CWE type directly; this text is removed so that the model does not receive the label in its input.
The question is which of the three features affects the model's decision most.
Four feature masking methods are compared: Preddiff (prediction difference analysis); Mean-Centroid Preddiff, which computes the contribution of a feature from the centroid of the clusters of prediction differences; Shapley Value; and SHAP.
The table below gives the order of each method on each data set.

| Method | Juliet test cases for Java | OWASP Benchmark |
|---|---|---|
| Preddiff | comment > code > import | code > import > comment |
| Mean-Centroid Preddiff | comment > code > import | code > import > comment |
| Shapley Value | comment > code > import | comment > code > import |
| SHAP | comment > code > import | comment > code > import |

On the Juliet test cases, all four methods rank the comments first; on the OWASP Benchmark, Preddiff and Mean-Centroid Preddiff rank the code body first, and Shapley Value and SHAP rank the comments first.

The stability value is 0 for Shapley Value and SHAP, whose orders are the same on the two data sets, and 0.67 for Preddiff and Mean-Centroid Preddiff.
On the Juliet test cases, each method has a distance of zero to the other methods.
On the OWASP Benchmark, Preddiff and Mean-Centroid Preddiff rank the features differently from Shapley Value and SHAP; the paper reports 0.33 as the average distance of Preddiff and of Mean-Centroid Preddiff from the other two methods.
The paper concludes that Shapley Value and SHAP are more stable than Preddiff and Mean-Centroid Preddiff and achieve a higher consistency.

### An image classifier (case study 3)

The model is ResNet50, pre-trained on ImageNet, and the data are 1,000 images sampled from the ImageNet validation set.
Six methods based on Class Activation Mapping (CAM), which highlights the parts of an image that are discriminative for the model, are compared: Grad-CAM, EigenCAM, Grad-CAM++, Grad-CAMEW, XGrad-CAM, and HiResCAM.
The explanation summary is the prediction change between the original image and the image masked with the saliency map, as in the example below.

<figure>
<a href="../../assets/img/publications/xai-process/prediction-change.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/prediction-change.jpg" alt="An image of a collie, its Grad-CAM saliency map, and the image masked with the saliency map"></a>
<figcaption>Left: the original image, with the ground truth label "collie".
Middle: the saliency map generated by Grad-CAM; it is brightest (yellow) over the dog's head.
Right: the masked image, which is darker where the saliency map is dark.
The model's prediction score is 28.17% lower on the masked image than on the original image.
&copy; 2022 IEEE.</figcaption>
</figure>

The distance between two summaries is the absolute difference of their prediction changes.
For stability, the prediction change on each image counts as one summary, and the distances between all pairs of images are averaged: Grad-CAMEW has the lowest mean distance, 14.5112; EigenCAM has the highest, 29.0685.
For consistency, Grad-CAMEW is the baseline.
The mean distance to Grad-CAMEW is 2.1838 for Grad-CAM++, between 4.2851 and 4.2852 for Grad-CAM, XGrad-CAM, and HiResCAM, and 23.4215 for EigenCAM.
Grad-CAM++ is the closest to Grad-CAMEW, and EigenCAM the farthest.
The figure below shows the distributions of these distances.

<figure class="pair">
<div class="panels">
<a href="../../assets/img/publications/xai-process/case3-stability.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/case3-stability.jpg" alt="Violin plot of the stability distances of six CAM-based methods"></a>
<a href="../../assets/img/publications/xai-process/case3-consistency.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/xai-process/case3-consistency.jpg" alt="Violin plot of the distances between Grad-CAMEW and five other CAM-based methods"></a>
</div>
<figcaption>Case study 3.
Left: stability, the distribution of the distances between the prediction changes of each method over 1,000 images.
Right: consistency, the distribution of the distances between Grad-CAMEW and each other method.
Each blue shape shows the distribution of the distances and is wider where more distances lie; the green line and the number next to it give the mean.
&copy; 2022 IEEE.</figcaption>
</figure>

## Related work of mine

- Mean-Centroid Preddiff, one of the methods of case study 2, is from the preprint of [the Computer 2023 paper](../trustworthy-xai-evaluation/).
- [The TCC 2024 paper](../xai-service/) (IEEE Transactions on Cloud Computing) implements the consistency evaluation of this paper in the evaluation microservice of its XAI service; its experiments use explanation stability, the metric within one method.
- [The MAKE 2024 paper](../vulnerability-xai/) refers to the taxonomy and to the explanation consistency metrics of this paper.
- [The ICSE-NIER &rsquo;26 paper](../redundancy-explainability/) names the consistency metrics of this paper as a measure of the explanatory value of an artifact.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@inproceedings{huang2022xaiprocess,
  author    = {Huang, Jun and Wang, Zerui and Li, Ding and Liu, Yan},
  title     = {The Analysis and Development of an XAI Process on Feature Contribution Explanation},
  booktitle = {2022 IEEE International Conference on Big Data (Big Data)},
  pages     = {5039--5048},
  year      = {2022},
  doi       = {10.1109/BigData55660.2022.10020313}
}
```

</details>

The asterisks in the author list mark equal contribution.
Figures are from the paper, &copy; 2022 IEEE, and are reused here by the authors.
Click a figure to open it at full size.
{: .note}
