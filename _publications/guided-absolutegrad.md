---
layout: publication
---

{% comment %}
Reading order: see the comment at the top of _publications/mlxops4medic.md.
Source: /Users/yinnnyou/workspace/cv_xai_paper (main.tex and the files it inputs).
Licence: CC BY 4.0, as stated on the paper's page at caiac.pubpub.org.
{% endcomment %}

Guided AbsoluteGrad is a gradient-based method that explains an image classifier's prediction with a saliency map, a heat map that highlights the pixels according to their contribution to the prediction; it computes the gradients of the model's output with respect to several modifications of the image, uses the magnitude of both positive and negative gradients, and uses the variance of the gradients across the modifications to reduce noise.
The paper also defines an evaluation metric, RCAP (ReCover And Predict), and in three case studies the method scores higher on it than seven other gradient-based methods: on ImageNet-S, 0.4377 against 0.3809 for the next best of the seven.
The figure below compares the saliency maps of Guided AbsoluteGrad and eight other methods on one image.
{: .lead}

<figure>
<a href="../../assets/img/publications/guided-absolutegrad/examples.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/guided-absolutegrad/examples.jpg" alt="An image of a frog and the saliency maps that nine explanation methods produce for it, next to the ground-truth segmentation"></a>
<figcaption>Top row, left to right: the input image and the saliency maps of Vanilla Gradient, Guided Backpropagation, Integrated Gradients, Guided IG, and BlurIG.
Bottom row: SmoothGrad, AbsoluteGrad (Guided AbsoluteGrad without the variance guide), Guided AbsoluteGrad (red label), Grad-CAM, and the ground-truth segmentation of the frog, a mask that marks the frog in yellow.
The saliency values are normalized, and the color bar on the right maps colors to values.
Guided AbsoluteGrad gives high saliency to the area of the frog and low saliency to the background.</figcaption>
</figure>

## The problem

One earlier work divides saliency map methods into three branches: CAM-based, gradient-based, and perturbation-based.
CAM-based (class activation map) methods such as Grad-CAM rely on the model's feature maps and accumulated gradients, and produce smooth saliency maps of low resolution.
The paper focuses on gradient-based methods.
Gradient-based methods take the gradient of the model's output for a class with respect to the input image, and use these gradient values as the explanation.
Some of them, such as SmoothGrad, reduce noise by modifying the input several times and aggregating the gradients into one saliency map.

Interpreting the negative gradient remains a challenge.
A negative gradient means that increasing the pixel value would lower the model's output for the class.
Earlier works assume that the negative gradient is either noise or an effect that depends on the dataset and the model.
In practice, negative gradients are excluded during backpropagation or summed with the positive gradients.
Another study indicates that negative gradients also play a significant role in feature attribution, the contribution of each input feature (here, each pixel) to the prediction, on remote sensing imaging.
The paper aims to identify the role of the negative gradient and to use it to generate better saliency map explanations.

## How the method works

1. For each image, the method computes the gradient of the model's output for the class with respect to several modifications of the image; each gradient is a saliency map.
   The paper modifies the image by adding Gaussian noise and uses 20 modifications in the experiments.
2. It takes the absolute value of each gradient, so that the magnitude of both positive and negative gradients counts as feature attribution, and averages over the modifications.
   The paper calls this intermediate result AbsoluteGrad.
3. It computes the variance of the gradients across the modifications.
   The idea is that the more important a feature is, the more its gradient varies from negative to positive under the modifications.
4. It turns the variance into a variance guide: values at or above the *p*-th percentile are set to 1, and the others keep their variance value.
5. It multiplies the absolute gradients by the guide to obtain the explanation.

In summary, the absolute gradient and the mean aggregation determine how much contribution a feature has, and the variance guide determines whether the feature is important.
The figure below shows these steps on an image of a dog.

<figure class="narrow">
<a href="../../assets/img/publications/guided-absolutegrad/process.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/guided-absolutegrad/process.jpg" alt="Flow diagram of the Guided AbsoluteGrad algorithm on an image of a dog"></a>
<figcaption>Top: the input x is modified n times.
Middle right: the gradient of each modified image is computed.
Left column, below the input: summing the gradients gives SmoothGrad; summing the absolute gradients gives AbsoluteGrad; multiplying AbsoluteGrad by the variance guide gives Guided AbsoluteGrad.
Bottom right: the gradient variance (VarGrad) is filtered with the percentile p to form the variance guide (bottom middle).
Each result's label has the color of the arrows that lead to it: blue for SmoothGrad, green for AbsoluteGrad, orange for VarGrad, magenta for the variance guide, and red for Guided AbsoluteGrad.
The line numbers refer to the algorithm in the paper.</figcaption>
</figure>

## The RCAP metric

RCAP evaluates two objectives of a saliency map.
The features whose saliency is above a lower-bound percentile form the focus area, and the rest form the noise area.
Localization: whether the focus area covers more of the target object and less of the background.
Visual noise level: whether the map puts more saliency in the focus area and less in the noise area.
The figure below shows the two areas for two images.

<figure>
<a href="../../assets/img/publications/guided-absolutegrad/areas.jpg" target="_blank" rel="noopener"><img src="../../assets/img/publications/guided-absolutegrad/areas.jpg" alt="Focus areas and noise areas of SmoothGrad, AbsoluteGrad, and Guided AbsoluteGrad for an image of flamingos and an image of an antelope"></a>
<figcaption>Left: the two input images, flamingos (top row) and an antelope (bottom row).
In each box, from left to right: a method's saliency map, its focus area, and its noise area; the areas are separated at the 60th percentile, so the highest 40% of the saliency values form the focus area.
White pixels are where the saliency value is kept.
Top row: the focus area of SmoothGrad (left box) is sparse, and that of Guided AbsoluteGrad (right box) is dense.
Bottom row: AbsoluteGrad (left box) and Guided AbsoluteGrad (right box) have close saliency values in the focus area, but AbsoluteGrad assigns more saliency to the noise area; in the saliency maps, the background is purple for AbsoluteGrad and black for Guided AbsoluteGrad.
The paper concludes that when two saliency maps explain the target object equally well, the noise level should be considered.</figcaption>
</figure>

To compute RCAP, the features are ranked by saliency value and partitioned at a fixed percentile interval, from the highest value down to the lower bound.
Starting from a baseline image, for instance a black image, the partition with the highest saliency is recovered first and each further partition is added to it, which gives several recovered images.
For each recovered image, RCAP multiplies two terms.
The first is the ratio of the recovered saliency to the total saliency of the map, which measures the visual noise level.
The second is the model's softmax confidence for the explained class on the recovered image, which measures localization.
RCAP is the mean of these products.

The paper states two propositions on how RCAP evaluates the two objectives.
Proposition 1: when two saliency maps have similar visual noise levels, the one whose focus area covers more of the target object should get the higher RCAP.
Proposition 2: when two saliency maps cover the target object similarly, the visually noisier one should get the lower RCAP.
The paper proves Proposition 2 on an idealized case: two saliency maps shaped as Gaussian distributions with the same center, of which the one with the larger spread is the noisier.
It tests Proposition 1 with reversed variants of five methods, which swap high and low saliency values: the reversed variants get worse results than their original methods in every metric the paper reports, except the RCAP of reversed Integrated Gradients and reversed Guided Backpropagation on ISIC, which is slightly higher; the paper takes this as matching Proposition 1.
Existing metrics that remove or recover features, such as DAUC (features removed; a lower value is better) and IAUC (features recovered; a higher value is better), also satisfy Proposition 1, but they consider only the rank of the saliency values and are not sensitive to the change in visual noise level that Proposition 2 describes.

## Results

The experiments use three cases: ImageNet-S with ResNet-50 (3,976 images), images of the International Skin Imaging Collaboration (ISIC) challenge with EfficientNet (3,000 images), and Places365 with DenseNet-161 (5,432 images).
Only samples that the model predicts with over 90% confidence on the ground-truth class are used.

### Comparison with other methods

The table gives the RCAP score of each method; a higher score is better.

| Method | ImageNet-S | ISIC | Places365 |
|---|---|---|---|
| **Guided AbsoluteGrad** | **0.4377** | **0.5714** | **0.1562** |
| VarGrad | 0.3809 | 0.5079 | 0.1230 |
| SmoothGrad | 0.1067 | 0.3644 | 0.0480 |
| Integrated Gradients | 0.0449 | 0.3441 | 0.0250 |
| Guided Backpropagation | 0.1721 | 0.3237 | 0.1116 |
| Guided IG | 0.0897 | 0.3567 | 0.0301 |
| BlurIG | 0.0853 | 0.4097 | 0.0602 |
| Vanilla Gradient | 0.0340 | 0.3237 | 0.0132 |
| Grad-CAM (CAM-based) | 0.4059 | 0.6410 | 0.2708 |

Guided AbsoluteGrad has the highest RCAP of the gradient-based methods in all three cases.
ImageNet-S is the case that has ground-truth segmentation, and there the method also has the best Log-Cosh Dice Loss and mean absolute error of the gradient-based methods; these two metrics compare the saliency map with the segmentation.
On IAUC, among the gradient-based methods, it ranks first on ImageNet-S, third on ISIC, and second on Places365.
On DAUC, where a lower value is better, it is the best of the gradient-based methods on ISIC and worse than their average on ImageNet-S and Places365.
Compared with Grad-CAM, a CAM-based method, it has a higher RCAP on ImageNet-S and the closest RCAP of the gradient-based methods in the other two cases.
On ImageNet-S, Grad-CAM has a better Log-Cosh Dice Loss and IAUC than all gradient-based methods, and Guided AbsoluteGrad is the closest to it.

### The effect of the variance guide

With no variance guide (*p* = 0), the method is AbsoluteGrad.
Raising *p* to the 85th percentile increases RCAP by 41.66% on ImageNet-S, 51.38% on ISIC, and 44.24% on Places365, while DAUC and IAUC remain stable.
On ImageNet-S, the mean absolute error follows the same trend as RCAP, while the Log-Cosh Dice Loss, for which lower is better, is lowest at *p* = 45 (0.2378) and highest at *p* = 85 (0.2679).
The comparison with other methods above uses *p* = 85.
The paper concludes that the variance guide improves the visual noise level without losing much localization, and that DAUC and IAUC are insensitive to the change in noise level.

### The same processing in other methods

The paper applies five variants of gradient processing to SmoothGrad, Integrated Gradients, Guided IG, BlurIG, and Guided Backpropagation: positive gradients only, negative gradients only, absolute gradients, the variance guide, and absolute gradients with the variance guide.
Each variant's score is divided by the score of its original method and averaged over the five methods, so 1.0 means no change.
With absolute gradients and the variance guide together, this average ratio for RCAP is 2.86 on ImageNet-S, 1.35 on ISIC, and 3.32 on Places365.
The paper reports that positive gradients only generally improve performance, negative gradients only lead to minimal degradation, and absolute gradients, the variance guide, or both tend to improve performance more in general.
In RCAP, the variance guide alone or with absolute gradients gives the two highest ratios in all three cases.

## Related work of mine

- [MLXOps4Medic](../mlxops4medic/) (IEEE Access 2025) assesses a model with Guided AbsoluteGrad explanations and RCAP in its comparison with MLflow.
- [PROV-MLXOps](../prov-mlxops/) (SOC4AI 2025) uses the method and RCAP as the explainable AI (XAI) service and the XAI evaluation service of its case study.
- [The ICSE-NIER &rsquo;26 paper](../redundancy-explainability/) uses RCAP as the explanatory value in its redundancy cost.

## Citation

<details markdown="1" open>
<summary>BibTeX</summary>

```bibtex
@article{huang2024guided,
  author    = {Huang, Jun and Liu, Yan},
  title     = {Guided AbsoluteGrad: Magnitude of Gradients Matters to Explanation's Localization and Saliency},
  journal   = {Proceedings of the Canadian Conference on Artificial Intelligence},
  year      = {2024},
  month     = may,
  publisher = {Canadian Artificial Intelligence Association (CAIAC)},
  doi       = {10.21428/594757db.2df690ff}
}
```

</details>

Figures are from the paper and are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Click a figure to open it at full size.
{: .note}
