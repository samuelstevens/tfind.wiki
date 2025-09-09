Let's use this as an on-going logbook for project management.

# 03/22/2025

1. We can use sparse autoencoders (SAEs) to discover precise semantic concepts in vision models. (prior work, but recent)
2. Using a more specific dataset to train the SAE leads to more specific semantic concepts (known in LLMs, but not formally studied in SAEs for vision models)
3. We train an SAE on a large dataset of butterfly images and train an SAE that discovers precise different traits in butterfly images (new but not exciting yet)
4. We use this SAE to find traits that are present in Heliconius Erato but NOT Heliconius Melpomene (these traits are known to taxonomists)
5. We use this SAE to find traits that are present in Heliconius XX but NOT Heliconius YY (these traits are NOT known to taxonomists and are a viable scientific discover)

Here are the experiments we need to run:

1. Train a ReLU SAE on DINOv2/ImageNet-1K activations.
2. Train a ReLU SAE on DINOv2/butterfly activations.
3. Inspect visual features for both SAEs.
4. Filter SAE features based on Heliconius Melpomene/Erato images.
5. Verify if the features match the Melpomene/Erato trait.
6. Repeat 4 and 5 on XX/YY to find a new trait.

I'm sure this will work on the first try :)

# 03/31/2025

Some individual tasks:

* [ ] [Jake] Train a ReLU SAE on DINOv2/ImageNet-1K activations. This can be done right away because we know it works.
* [ ] [Jake] Train a ReLU SAE on DINOv2/iNat21 activations. This can be done right away because we know it works. 
* [ ] [Sam] Create one or more datasets of butterflies *for training*. These can contain images from iNat21, ToL-10M or ToL-250M. 
* [ ] Train a ReLU SAE on DINOv2/Butterfly activations. This depends on the previous bullet point.
* [ ] [Sam] Get a list of butterfly mimic pairs, with and without diagnostic traits. We need Neil, Dan and/or Christopher for this.
* [ ] [Sam & Jake] Formalize the trait discovery task as a computational problem. Describe it mathematically.
* [ ] Write a script to evaluate SAEs on the butterfly mimic pairs on the task of trait discovery.

# 04/01/2025

Jake and I met:

We learned that 
* H. melpomene vs erato is our biggest specimen image pair. 
* H. melpomene vs elevatus is bounded by elevatus with 56 images.
* We need other sources of data for evaluation. And they might not be specimen images. Rather, can we identify traits using species-labeled in-situ images?

Discussion around computational framing:

* What if the SAE discovers an "erato" feature?
* Do we have to fine-tune on classification?
* We want traits that are *well-describable*, and we want "erato"-specific traits that are not just the "entire erato". 
* We have this notion of specificity that's important for a trait.
* How do we convince CS/AI people that "two ecologists we're friends with thought this was cool and that's sufficient evaluation"?

# 04/09/2025

Comimic Erato/Melpomene subspecies of interest:
|H. Erato subspecies|Count|H. Melpomene subspecies|Count|Total|
|-------------------|-----|-----------------------|-----|-----|
|H. Erato lativita|1827|H. Melpomene malleti|898|2725|
|H. Erato cybria|1030|H. Melpomene cythera|55|1085|
|H. Erato notabilis|310|H. Melpomene plesseni|251|561|
|H. Erato hydara|140|H. Melpomene melpomene|237|377|
|H. Erato venus|208|H. Melpomene vulcanus|103|311|
|H. Erato demophoon|221|H. Melpomene rosina|64|285|
|H. Erato phyllis|194|H. Melpomene nanna|77|271|
|H. Erato erato|33|H. Melpomene thelxiopeia|1|34|
|H. Erato favorinus|0|H. Melpomene amaryllis|33|33|
|H. Erato almafreda|3|H. Melpomene meriana|18|21|
|H. Erato etylus|3|H. Melpomene ecuadorensis|14|17|
|H. Erato emma|0|H. Melpomene algaope|2|2|
|H. Erato microclea|0|H. Melpomene xenoclea|0|0|

Todo:
* [ ] Identify remaining comimic pairs (see H. melpomene vs H. elevatus)
* [ ] Train SAE on activations of ImageNet (Jake)
* [ ] Generate iNat activations
* [ ] Train SAE on iNat activations
* [ ] Generate butterfly activations (Jake)
* [ ] Train SAE on butterfly activations (Jake)

# 04/17/2025

**Trait‑Discovery Report—Key Takeaways** (Mr Gippity)

### 1. Terminology  
- **Granularity**: how narrowly an interpretability map localizes signal.  
- **Two trait‑agnostic metrics**  
  - **Entropy** (H): pixelwise Shannon entropy of the normalized heat‑map. ↓H ⇒ narrower, more specific.  
  - **Spatial autocorrelation** (Moran’s I or similar): measures local coherence. ↑I ⇒ structured (edges, stripes, ordered dots).


### 2. Why Entropy+Autocorrelation?  
| Scenario                               | Entropy | Autocorr. | Interpretation                    |  
|----------------------------------------|---------|-----------|-----------------------------------|  
| Tight, structured feature (edge, dot)  | Low     | High      | High‑quality granular trait       |  
| Tight, random blob                     | Low     | Low       | Localized noise / artifact        |  
| Large, structured pattern (broad band) | High    | High      | Coarse but meaningful             |  
| Diffuse noise                          | High    | Low       | Worst case                        |

Together they:  
1. **Remain label‑free** (trait discovery friendly).  
2. Penalize both random noise and overly diffuse heat‑maps.

### 3. Known Weaknesses  
- **Label dependence via prediction**: If “quality” = predictive power, the system chases any correlates (e.g., lighting, camera artifacts).  
- **Resolution / scale sensitivity**: H and I change with image size & preprocessing.  
- **Trait interactions ignored**: metrics score single heat‑maps; biology often uses combinations.  
- **Missing causal grounding**: high score ≠ causally relevant trait.  
- **Dynamic traits**: age/seasonal changes can lower scores even when biologically critical.  
- **Human‑interpretability gap**: high‑ranked traits may be hard to explain biologically.


### 4. Trade‑off Insight  
- Coarse traits usually drive **species/sex prediction**; fine traits differentiate **individuals / cryptic species**.  
- Over‑focusing on granularity can hurt broad‑class accuracy; ignoring it misses subtle discoveries. A hierarchical blend is ideal.



### 5. Critique of “Weighted‑Sum” Framework  
> Score = α · PredictivePower + β · (–Entropy) + γ · Autocorr.

Fundamental risks  
1. **Confirmation bias**: optimizes for known labels, suppressing novel unlabeled traits.  
2. **Artifact capture**: camera/system quirks can score high.  
3. **No guarantee of biological meaning**: high score may still be irrelevant.  

**Bottom line:** useful as a *filter*, not as sole arbiter of trait quality.

### 6. Practical Recommendations  
1. **Keep H & I as quick, universal filters.**  
2. **Add unsupervised diversity objective** (e.g., novelty search) to escape label bias.  
3. **Periodically benchmark against expert‑annotated traits** to calibrate weights.  
4. **Inspect high‑scoring heat‑maps manually/with LLM‑judge** on a small batch to sanity‑check biological plausibility.  
5. **Store multi‑scale versions** of heat‑maps to reduce resolution sensitivity.

> Use the entropy + autocorrelation duo for fast triage, but pair it with unsupervised exploration and intermittent expert validation to ensure genuinely new, biologically meaningful trait discovery.

# 05/14/2025

Quick notes from reading Matryoshka SAE paper:
- Using matryoshka SAEs for this project is likely a better way to go. It may help to prevent the feature splitting/absorption that is a big problem with the current basic SAE architecture.
- Performing a similar linear regression probing experiment for feature absorption is also probably a really good idea. It may be a good way to quantify the performance of these models for diagnostic trait recovery and may be a good way to compare our model's performance to existing models.


Plus, a general note:
- Now that we have more time, we should consider expanding our experiments, both within butterflies and to other datasets. Within butterflies, we may want to consider an even more restricted experiment just focusing on the two most common co-mimic subspecies in the Cambridge dataset. Outside of butterflies, we could consider looking into some other sources of data that have diagnostic traits, like birds. 

# 05/20/2025

We likely want a test set of some kind to compare different baselines. I think CUB-200-2011 will be the de-facto recommendation from reviewers, but I think this applies equally well to any image-level trait dataset.

We want to measure how precise different methods are at identifying a trait and how well traits are recovered, with some minimum threshold on precision, for different methods. 

CUB-200-2011 has 6K images in the test set, each annotated with 312 different binary traits, like "has blue feathers" or "has red eyes". We want to find an SAE feature for each trait. We also should compare some baselines like 

1. Dot product with random activations (random directions in the embedding space)
2. Dot product with principal components (PCA) of the activation training data.
3. Dot product with k-means centroids, fit on the activation training data.
4. Linear probes trained specifically for binary classification on the activations. This should represent an upper bound on precision.

For each trait and each potential feature (vector), we can pick out the best feature by measuring precision@k (different k to k-means) by taking the top-k images as ranked by the feature and measuring how many actually contain the trait, using the trait labels. Let me make this concrete.

Broadly, we want to get a matrix `scores` of scores $\in \mathbb{R}^{n \times d}$ where $n$ is the 6K images in CUB-200-2011 and $d$ is the number of candidate features in a method (24K for SAE, maybe only 2048 for PCA). 

Once we do, we can take the top `k` images for a given feature `f` with `np.argsort(scores[:, f])[-k:]`. Then we can see, for given trait `t`, how many of those images actually have the trait `t`. That's precision@k for trait `t` and feature `f`. 

* Mean precision@k: What is the mean precision@k across all traits for each method? 
* Aggregate recall: How many traits have at least one feature with precision@k > 0.8 for each method? 

Some pseudocode below.

```py
# D = ViT residual dimension
# S = Sparse dimension
# N = Number of images in dataset.
# P = Number of patches per image.
import numpy as np
from sklearn.decomposition import PCA
from sklearn.cluster import KMeans

import saev

vit_dataset = saev.activations.Dataset(...)

# SAE
sae = saev.nn.load(...)

# PCA baseline 
pca = PCA(n_components=2048).fit(vit_dataset)

# k-Means baseline
kmeans = KMeans(n_clusters=2048).fit(all_patches)

# Entry:
# 
#    scores[i,j] = a_{u,j}(x_i)
#
# is the scalar ``activation strength'' of direction u_j on image x_i.
sae_scores = []  
pca_scores = []
km_scores = []

for vit_acts_PD in dataset:
    sae_scores.append(einops.reduce(
        sae.encode(vit_acts_PD), 
        "patches d_sae -> d_sae", 
        reduction="max"
    ))
    # Might have to L2 normalize these vectors (both PCA and KMeans)
    pca_scores.append(einops.reduce(
        einops.einsum(
            vit_acts_PD, 
            pca.components_, 
            "patches dim, k dim -> patches k"
        ), 
        "patches k -> k", 
        reduction="max"
    ))
    km_scores.append(einops.reduce(
        einops.einsum(
            vit_acts_PD, 
            kmeans.centroids_, 
            "patches dim, k dim -> patches k"
        ), 
        "patches k -> k", 
        reduction="max"
    ))
    

sae_scores_NS = np.stack(sae_scores, axis=0)
pca_scores_NS = np.stack(pca_scores, axis=0)
km_scores_NS = np.stack(km_scores, axis=0)


def evaluate(
    scores: Float[np.ndarray, "N M"],
    y_true: Int[np.ndarray, " N"],
    k: int = 100,
) -> tuple[float, int]:
    """Calculate the feature with the best precision@k for a given trait.
    
    Args:
        scores: A ranking table; each feature (M) assigns a scalar value to each image (N). 
        y_true: 0/1 labels for a given trait (attribute) for all images.
    """
    N, M = scores.shape

    best_prec, best_j = 0.0, None
    for j in range(M):
        topk = np.argsort(scores[:, j])[-k:]
        prec = y_true[topk].mean()
        if prec > best_prec:
            best_prec, best_j = prec, j
    
    return best_prec, best_j

# Measure precision for each attribute in CUB-200-2011 using evaluate().
```

# 05/26/2026

I ran the random vector baseline with 8,192 prototypes on CUB 200.
Overall, the results were stronger than I predicted.
As a reminder, here's the experimental procedure again.

Goal: Evaluate different methods of choosing protoypes in ViT activation space for finding traits in images.

1. Pick a set of protoypes (vectors). These prototypes must satisfy this `Scorer` interface:

```python
class Scorer:
    def __call__(self, activations: Float[Tensor, "B D"]) -> Float[Tensor, "B K"]: ...

    @property
    def n_prototypes(self) -> int: ...
```

2. Choose the best prototype for each trait (312 binary attributes in CUB 200) with the highest average precision (AP) over the ~6K training images. All patches are scored via the above interface, then we take the max score over all patches in an image as an image-level score.
3. Measure each trait-specific prototype's score for each the ~6K test images. From this we can calculate each trait's AP. We can also calculate mean AP (mAP) across all 312 traits.

Using a random set of prototypes led to very strong results.

With 8192 prototypes (1024 x 8), we get a mAP of 0.864.
With 1024 prototypes, we get a mAP of 0.858.
With 128 prototypes, we get a mAP of 0.855.

Color and pattern attributes have very high AP.
Wing shape attributes are low AP.

A possible explanation: colors and patterns are pretty obvious features and might show up in only one patch.
Max-pooling over the image makes it easy.
Shapes require multiple patches, so random patches are unlikely to find the specific direction.
It's a weak explanation but it's what we have so far.

Possible explanations for such strong results:

1. 8192 is a big pool. For only 312 traits, that's a lot of options.
2. 6K training images is enough to prevent overfitting on the train set.
3. The traits are too easy: color is very simple and it gets quite high scores.

I tested hypothesis #1 and #2 by sweeping over `n_prototypes` and `n_train`.
The raw results are below, along with a graph visualization.

|   Prototypes |   Train |      mAP |       5% |      95% |
|--------------|---------|----------|----------|----------|
|          128 |      16 | 0.838336 | 0.584672 | 0.925063 |
|          128 |      64 | 0.84328  | 0.61134  | 0.927155 |
|          128 |     256 | 0.844236 | 0.617318 | 0.92509  |
|          128 |    1024 | 0.849561 | 0.616914 | 0.932712 |
|          128 |    5794 | 0.864806 | 0.660373 | 0.936375 |
|          512 |      16 | 0.835533 | 0.57979  | 0.921742 |
|          512 |      64 | 0.841849 | 0.570539 | 0.929806 |
|          512 |     256 | 0.845989 | 0.602945 | 0.930535 |
|          512 |    1024 | 0.858065 | 0.654299 | 0.937016 |
|          512 |    5794 | 0.865186 | 0.650653 | 0.94162  |
|         2048 |      16 | 0.839093 | 0.574827 | 0.929895 |
|         2048 |      64 | 0.84648  | 0.656736 | 0.920138 |
|         2048 |     256 | 0.850884 | 0.591706 | 0.932471 |
|         2048 |    1024 | 0.859395 | 0.636532 | 0.934989 |
|         2048 |    5794 | 0.867621 | 0.671396 | 0.938671 |
|         8192 |      16 | 0.841456 | 0.63949  | 0.923007 |
|         8192 |      64 | 0.843862 | 0.593469 | 0.937366 |
|         8192 |     256 | 0.841481 | 0.602946 | 0.926301 |
|         8192 |    1024 | 0.864679 | 0.605401 | 0.934542 |

![graph](https://github.com/user-attachments/assets/b5110dee-a3a5-44e0-899e-3128be8ca744)

Here is a visual of the above table.

![graph with std](https://github.com/user-attachments/assets/c45e427a-716a-43a5-9a1e-192f8edd76c3)

Here is the same chart with 1 stddev error bars (stddev over all 312 traits). 
The stddev is all over; we could do bootstrapped confidence intervals.

Overall I would say that neither hypothesis #1 nor #2 are true, and that either:

1. These traits are too trivial.
2. My implementation ([here](https://github.com/OSU-NLP-Group/saev/tree/ring-buffer/contrib/trait_discovery)) is wrong.

# 05/27/2025

My implementation was wrong.
My code for loading traits was very wrong.
Very very wrong.

```py
cub_root = "/fs/ess/PAS2136/cub2011/CUB_200_2011_ImageFolder"
test_y_true_NT = cub200.data.load_attrs(cub_root, is_train=False).numpy()
n_test, n_traits = test_y_true_NT.shape

const_ap_T = np.array([sklearn.metrics.average_precision_score(test_y_true_NT[:,i], np.zeros(n_test)) for i in range(n_traits)])
print(const_ap_T.mean())  # -> 0.83
```

I fixed this in [c489e4a](https://github.com/OSU-NLP-Group/saev/commit/c489e4a3e0cc9deb8983c816780e8bbd5d707ea5).

With this update, then our table looks like:

|   Prototypes |   Train |      mAP |         5% |      95% |
|--------------|---------|----------|------------|----------|
|          128 |      16 | 0.103469 | 0.00422779 | 0.357801 |
|          128 |      64 | 0.133899 | 0.00410075 | 0.488794 |
|          128 |     256 | 0.169785 | 0.00364236 | 0.530993 |
|          128 |    1024 | 0.153601 | 0.00392851 | 0.458499 |
|          128 |    5794 | 0.150209 | 0.00425978 | 0.48719  |
|          512 |      16 | 0.10293  | 0.00343484 | 0.36127  |
|          512 |      64 | 0.127226 | 0.00347708 | 0.443757 |
|          512 |     256 | 0.167894 | 0.00435084 | 0.537646 |
|          512 |    1024 | 0.181973 | 0.00397084 | 0.535357 |
|          512 |    5794 | 0.206456 | 0.0034702  | 0.525066 |
|         2048 |      16 | 0.106846 | 0.00325554 | 0.332599 |
|         2048 |      64 | 0.15091  | 0.0037288  | 0.533692 |
|         2048 |     256 | 0.186111 | 0.00387836 | 0.535279 |
|         2048 |    1024 | 0.208857 | 0.00446532 | 0.553357 |
|         2048 |    5794 | 0.225127 | 0.00421674 | 0.61467  |
|         8192 |      16 | 0.104258 | 0.00363135 | 0.38363  |
|         8192 |      64 | 0.141801 | 0.00343469 | 0.463187 |
|         8192 |     256 | 0.185463 | 0.00436711 | 0.570816 |
|         8192 |    1024 | 0.223924 | 0.00522286 | 0.591821 |
|         8192 |    5794 | 0.24071  | 0.00356492 | 0.613314 |

Way better.

Here is the graph:

![updated graph](https://github.com/user-attachments/assets/0ee6148b-cc31-4d9a-a5ac-dd232e858fbd)

# 07/31/2025

Trained some SAEs, baby.

![Pareto tradeoff of MSE and L0](https://github.com/user-attachments/assets/ff0d2998-a898-436b-98b0-5c929ad9819a)

This is all iNat21 train_mini, only considering the best point. Some trends:

- SigLIP 2 is easier than DINOv2.
- Earlier layers are easier than later layers.


# 09/09/2025

I'm looking at butterflies! Here are some qualitative examples of trends that I've noticed.

![Latent 1281 of q49kbi2i](https://github.com/user-attachments/assets/c854b4bb-e0c4-499e-9575-0033950922a7)
> Latent 1281 of q49kbi2i (Layer 14/24 of DINOv3 on Jiggins data)

Latent 1281 is the highest F1 on *Heliconius erato ssp. cyrbia* with f1=0.86, prec=0.98 and recall=0.76. And the trait looks pretty good!

Unfortunately, this is not always the case.

![Latent 10996 of g49kbj2j](https://github.com/user-attachments/assets/e22b490d-ec41-4fa4-b974-7969823b2138)
> Latent 10996 of q49kbi2i (Layer 14/24 of DINOv3 on Jiggins data)

Latent 10996 is the highest F1 on *Heliconius erato ssp. venus*, with f1=0.718, prec=0.699, recall=0.738. But the trait is clearly spurious!

![Latent 13578 of g49kbj2j](https://github.com/user-attachments/assets/94f6bb5f-e5f5-42e2-9218-0cad37297877)
> Latent 13578 of g49kbj2j (Layer 14/24 of DINOv3 on Jiggins data)

Latent 13578 is the highest F1 on *Heliconius melpomene ssp. meriana*, with f1=0.864, prec=0.941, recall=0.800. This trait is also clearly spurious!

![Latent 10244 of g49kbj2j](https://github.com/user-attachments/assets/39f30245-bbb8-4788-8386-17cc68c7ce92)
> Latent 10244 of g49kbj2j (Layer 14/24 of DINOv3 on Jiggins data)

Latent 13578 is the highest F1 on *Heliconius erato ssp. notabilis*, with f1=0.665, prec=0.506, recall=0.966. This trait looks good, but is low-precision.

Some of these trends continue with higher layers (22):
![Latent 14763 of vde7lady](https://github.com/user-attachments/assets/77aa76b1-6cd6-4d58-baad-fd8966961be6)
> Latent 14763 of vde7lady (Layer 22/24 of DINOv3 on Jiggins data)

Latent 14763 is the highest F1 on *Heliconius erato ssp. cyrbia* with f1=0.844, prec=0.962, recall=0.753. This trait looks good! But we need an expert now I think.


