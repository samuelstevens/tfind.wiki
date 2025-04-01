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