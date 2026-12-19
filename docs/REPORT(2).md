# Lab 03 Report: Transfer Learning for Image Classification

**Course:** CCSFEN1L Software Engineering

**Members:** Abrenilla, Alfonso Gabriel; Gapatan, Jian; Clarion, Zairiel

**Notebook:** `labs/lab03/lab03.ipynb`

## 1. Setup

- **Dataset:** CIFAR-10 subset (fallback option), classes `airplane`, `bird`, `ship`.
- **Size:** 300 training and 100 validation images per class (900 train / 300 val). Balanced.
- **Model:** ResNet-18, two ways:
  - **Transfer learning:** ImageNet weights; only `layer4` and a new `fc` head trained.
  - **From scratch:** same architecture, random init, all layers trained.
- **Shared settings:** same data, 3 epochs, Adam, lr = 1e-3 (reduced from 8 epochs because of compute limits).
- **Augmentation:** random resized crop and horizontal flip on training data only; validation uses resize + center crop. Both use the pretrained mean/std.

## 2. Results

| Metric (validation, epoch 3) | Transfer learning | From scratch |
| --- | --- | --- |
| Final validation accuracy | **0.863** | 0.573 |
| Macro F1 | **0.862** | 0.567 |
| Training time (3 epochs) | **183 s** | 309 s |

Per-class report for the transfer model:

| Class | Precision | Recall | F1 |
| --- | --- | --- | --- |
| airplane | 0.895 | 0.770 | 0.828 |
| bird | 0.887 | 0.860 | 0.873 |
| ship | 0.821 | 0.960 | 0.885 |

### Learning curves

![Validation accuracy and loss per epoch, transfer learning vs from scratch](learning-curve_plot.png)

### Interpretation

The pretrained model hit 0.850 validation accuracy after one epoch and 0.863 after three, with validation loss dropping from about 0.81 to 0.38. The scratch model went from 0.507 to 0.573, and its loss fell from about 1.16 to 0.87. Training accuracy (0.567) sits close to validation accuracy, which points to undertraining, not overfitting.

Transfer learning was also about 40% faster, since the backward pass skips the frozen early layers. The macro F1 gap is about 0.30, the same as the accuracy gap, which makes sense with balanced classes. The pretrained model needs fewer epochs because the ImageNet features (edges, textures, shapes) are already in place, so only the last block and the head have to adapt. The scratch model has to learn all of that from 900 images.

## 3. Error analysis

![Misclassified validation images](Misclassified_images.png)

The fifth image is a dark, triangular delta-wing aircraft seen from above against a pale sky, and the model predicted bird. My proposed cause is that it looks like another class. From above, a flying wing has outstretched, swept wings and no fuselage or tail, which is close to the silhouette of a gliding bird. The background may play a part too: birds are often photographed against pale sky with cloud, so the model may have used sky as a cue for "bird". It has probably learned from mostly conventional airplanes (a long body, a tail, and wings) and has seen few shapes like this one.

Other images point the same way. The second and fourth are the same kind of dark triangular aircraft, and both were predicted as ship. So this shape fails in two different ways, bird and ship, which suggests the model has no good idea what it is. The sixth image is another dark aircraft predicted as bird. It is a possible match, but I would not call it confirmed.

Two other images have different causes. The first is blurry and low resolution (CIFAR images are only 32×32 before being upscaled to 224×224). The third is a toy-like airplane with a brown triangular object below it, so the second object may be confusing the model.

I would check this by, first count how many training airplanes are delta-wing shapes. Paste these aircraft onto plain backgrounds, to see whether the sky or the aircraft drives the prediction. The most direct test is adding similar aircraft to training and seeing whether the errors go away.

## 4. Saved model

Fine-tuned weights saved to `labs/lab03/resnet18_finetuned.pt`.

## 5. Contributions

- Abrenilla, Alfonso Gabriel: **Contributed in Task 4 & REPORT.md**
- Gapatan, Jian: **Notebook, Contributed in Task 1 & 3**
- Clarion, Zairiel: **Proofread & Contributed in REPORT.md**

## 6. Reproducibility

The notebook runs top to bottom with **Runtime > Restart session and run all**. It downloads CIFAR-10 and builds the subset automatically (`USE_CIFAR = True`).

## 7. AI Use Disclosure
 
- **Tool used:** Claude (Anthropic), Sonnet 5.5 (Medium).
- **What it was used for:** Claude was given the lab instructions and our completed notebook (`lab03.ipynb`) and used them to draft the outline and wording of this report (`report.md`). That covers the structure, the results tables, the interpretation text, and the error-analysis write-up.
- **What came from us:** All code was run by us in Colab. The metrics (accuracy, macro F1, training times), the 41 misclassified images, the figures, and the written answers and error-analysis reasoning in the notebook are our own outputs and work. Claude reorganized these into the report format and did not run any experiments.
- **How we checked it:** We compared every number in the report (accuracy, macro F1, training times, misclassified count) against the outputs in our notebook, confirmed the figures match our own run, and edited the interpretation and error-analysis text so it reflects what we understood from our results.
- **Not covered by the AI draft:** The topic bank entry and the contributions section are our own to complete.