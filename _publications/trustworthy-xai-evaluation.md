---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: the published article (PDF in Zotero, item 8E2XKY69).
Figures: cut from the published PDF. IEEE holds the copyright; each caption carries "(c) 2023 IEEE".
{% endcomment %}

This article defines two metrics for evaluating explainable AI (XAI) methods, the consistency of their explanations and their runtime efficiency, and develops a new model-agnostic method, which treats the model as a black box: the mean centroid prediction difference (mean centroid PredDiff).
In the scholar search case, one of three case studies with nine other XAI methods, the new method is more consistent than the existing prediction difference method (PredDiff) at approximately 10% more time; across XAI methods, it is less consistent than the Shapley value and KernelSHAP, which take more time than both.
The figure below shows the three phases of the new method.
{: .lead}

<figure>
<a href="../../assets/img/publications/trustworthy-xai-evaluation/method.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/trustworthy-xai-evaluation/method.jpg" alt="Diagram of the three phases of the mean centroid PredDiff method"></a>
<figcaption>Phase 1 (from the dataset at the left to the prediction difference sets in the middle): each feature is masked in turn, and the black box model predicts on the masked instances and on the original ones (Prediction, at the bottom); for each masked feature, the prediction difference and the prediction on the original instance form one data point per instance.
Phase 2 (the Gaussian Mixture Model Cluster Tool, right of the middle): agglomerative clustering sets the number of clusters, a Gaussian mixture model, which describes the clusters with normal distributions, derives the centroid of the clusters, and the feature contribution value is the slope, or tangent, of the line from the origin to the centroid.
Phase 3 (right): the features are ranked by contribution value into a feature importance order.
&copy; 2023 IEEE.</figcaption>
</figure>

## The problem

An XAI method produces an explanation summary that relates the inputs of a model to its outputs.
One XAI method may give explanations of varying similarity across data samples, and several XAI methods may give explanations that vary from one another on the same dataset and model.
The consistency of these summaries is therefore essential for a trustworthy and accountable assessment of machine learning models.

The article starts from an observation in code vulnerability detection.
An XLNet model classifies vulnerable software code at the method level into common weakness enumeration (CWE) types, and three XAI methods rank the importance of three features: code, comment, and import statement.
The CWE label tokens are removed from the code comments, so that the model cannot learn the labels from the comments.
The Shapley value comes from coalition games and assigns each feature its contribution; KernelSHAP computes it with a weighted linear model; PredDiff removes each feature and measures the change in prediction.
The Shapley value and KernelSHAP rank the features as comment, code, import on two public datasets, Juliet and the Open Web Application Security Project (OWASP) Benchmark, while PredDiff ranks them as code, import, comment on OWASP.
The Shapley value and KernelSHAP also consume approximately 3 times and 20 times as much time as PredDiff, respectively.

## The two metrics

Consistency is measured on feature importance orders.
The features are masked one by one, each XAI method aggregates the prediction differences into feature contribution values, and ranking these values gives the feature importance order.
The Kendall tau ranking distance measures the distance between two orders; the larger the distance, the less consistent the two explanations are.
Two evaluation techniques are used: comparing with a baseline method, and cross validation among several methods.
The article places the two metrics in one evaluation process: it sets the XAI goals and criteria, defines the consistency measure, analyzes the time complexity, collects the explanation summaries, measures their consistency, and then decides whether an existing XAI method can be used or a new one is needed.

Runtime efficiency is the asymptotic time complexity in the number of data instances N and the number of features P.

| XAI method | Time complexity |
|---|---|
| Shapley value | &Theta;(N &times; P &times; 2<sup>P</sup>) |
| KernelSHAP | &Theta;(N &times; (2<sup>P</sup> + P<sup>3</sup>)) |
| PredDiff | &Theta;(N &times; P) |
| Mean centroid PredDiff (new) | &Theta;(N &times; P<sup>2</sup>) |

## The new method

The mean centroid PredDiff explains the effect of masking a feature by the difference relative to the prediction without masking, where the state-of-the-art methods consider the absolute prediction difference.
Its objective is a consistency comparable to the state-of-the-art methods with less computing time.
Its three phases are those of the figure above.
The feature contribution value takes into account the distribution density of the prediction changes of all the data samples.

## Results

### Image classification

A pre-trained ResNet50 detects face mask categories in 2,630 images with five labels.
For an image, the mean centroid PredDiff masks one 8 &times; 8 block of pixels at a time by filling it with zeros, which gives (256 &times; 256)/(8 &times; 8) = 1,024 masked images for a 256 &times; 256 image.
It is cross validated with six model-specific methods based on class activation mapping (CAM); model-specific methods read the gradients and neuron activations inside a neural network.
The saliency maps of the CAM-based methods show the active area of the image that contributes to the model's prediction.
The CAM-based methods measure how the prediction changes when the image is masked by the saliency map, and the mean centroid PredDiff summarizes how the prediction changes under the block masking.
Of the seven methods, EigenCAM has the widest range of prediction change distances over the 2,630 images, and the mean centroid PredDiff has the narrowest.
The article concludes that the mean centroid PredDiff is more consistent across all the images.

### Code vulnerability detection

The case of the observation above is evaluated again with the mean centroid PredDiff added.

| XAI method | Juliet test case | OWASP test case |
|---|---|---|
| PredDiff | comment > code > import | code > import > comment |
| Mean centroid PredDiff | comment > code > import | code > import > comment |
| Shapley value | comment > code > import | comment > code > import |
| KernelSHAP | comment > code > import | comment > code > import |

PredDiff and the mean centroid PredDiff have the same feature importance order, and so do the Shapley value and KernelSHAP; on the OWASP test case, the two pairs still differ.
The article leaves the choice among these XAI methods to security experts.

### Scholar search ranking

The model is S2Search, an open-source ranking model of the Semantic Scholar search engine, and the data are 542,877 articles of the arXiv dataset in 40 categories.
Each category is one dataset, and an article has six features.
For the comparison across datasets, the feature importance orders that a method gives on the 40 datasets are aggregated into one order, and the Kendall tau ranking distance (KTRD) is measured between this order and the order on each dataset; the mean centroid PredDiff, the Shapley value, and KernelSHAP are more consistent than PredDiff.
For the comparison across XAI methods, each of the four methods in turn is the baseline; the mean centroid PredDiff is more consistent than PredDiff but less consistent than the Shapley value and KernelSHAP.
The figure below shows both comparisons.

<figure>
<a href="../../assets/img/publications/trustworthy-xai-evaluation/consistency.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/trustworthy-xai-evaluation/consistency.jpg" alt="Two radar charts of the Kendall tau ranking distances of four XAI methods"></a>
<figcaption>Consistency in the S2Search case study.
In both radar charts, each axis is one XAI method, and the distance from the center is the 50th percentile of the normalized KTRD; a point closer to the center indicates a more consistent XAI method.
Left (a): across datasets.
Right (b): across XAI methods; each colored outline takes one method as the baseline and gives the distances of the other methods from it.
&copy; 2023 IEEE.</figcaption>
</figure>

In time consumption, PredDiff and the mean centroid PredDiff are more time efficient than KernelSHAP and the Shapley value.
The mean centroid PredDiff spends approximately 10% more time than PredDiff, because of the clustering computation.
The figure below shows the time consumption as the dataset grows.

<figure>
<a href="../../assets/img/publications/trustworthy-xai-evaluation/time.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/trustworthy-xai-evaluation/time.jpg" alt="Chart of the time consumption of four XAI methods as the dataset size grows, with an inset that enlarges the two lower curves"></a>
<figcaption>Time consumption, in seconds, as the dataset size increases in the S2Search case study; the label 1e3 at the top of the time axis means that its values are in thousands of seconds.
The two upper curves are the Shapley value and KernelSHAP.
The two lower curves, PredDiff and the mean centroid PredDiff, are enlarged in the inset at the top left for datasets of up to 50,000 instances; the time axis of the inset is in hundreds of seconds (1e2).
&copy; 2023 IEEE.</figcaption>
</figure>

The article concludes that the two metrics show a tradeoff between consistency and time efficiency.
When higher consistency and higher time efficiency cannot be achieved together, users decide which metric to prioritize.

## Related work of mine

- [The XAI process paper](../xai-process/) (IEEE Big Data 2022) uses the mean centroid PredDiff, citing the preprint of this article, in its code vulnerability case study.
- [The MAKE 2024 paper](../vulnerability-xai/) uses the mean centroid PredDiff as one of its two XAI methods.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@article{li2023trustworthy,
  author  = {Li, Ding and Liu, Yan and Huang, Jun and Wang, Zerui},
  title   = {A Trustworthy View on Explainable Artificial Intelligence Method Evaluation},
  journal = {Computer},
  volume  = {56},
  pages   = {50--60},
  year    = {2023},
  doi     = {10.1109/MC.2022.3233806}
}
```

</details>

Figures are from the article, &copy; 2023 IEEE, and are reused here by the authors.
Click a figure to open it at full size.
{: .note}
