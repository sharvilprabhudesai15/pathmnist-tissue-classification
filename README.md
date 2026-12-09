<h1 align="center">PathMNIST Tissue Classification</h1>

<p align="center">
  A CPU benchmark for identifying nine tissue types in colorectal histology patches.
</p>

<p align="center">
  <a href="pathmnist-classification.ipynb">Notebook</a> ·
  <a href="pathmnist-study-report.pdf">Study report</a> ·
  <a href="benchmark/test-results.csv">Benchmark results</a> ·
  <a href="#reproduce-the-study">Reproduce the study</a>
</p>

**The CNN reached 80.09% accuracy and 0.8007 macro-F1 on 8,000 held-out images.** The MLP was fastest at inference, while the RBF SVM scored between the two neural models. All three used the same train, validation, and test partitions.

## Benchmark results

| Model | Test accuracy | Macro-F1 | CPU fit | Inference per image |
| :--- | ---: | ---: | ---: | ---: |
| CNN | **80.09%** | **0.8007** | 111.94 s | 0.049 ms |
| PCA + RBF SVM | 68.28% | 0.6710 | **7.62 s** | 0.929 ms |
| MLP | 65.41% | 0.6379 | 10.38 s | **0.011 ms** |

<p align="center"><img src="assets/model-comparison.png" alt="Test scores, final training time, and warmed inference time for the SVM, MLP, and CNN" width="950"></p>

Timings come from one CPU run. Inference was measured after warm-up. The table and figures show the verified Python 3.13 rerun. The notebook's saved outputs and PDF record the original study, where the CNN scored 81.16%. The same model ranked first in both runs. The rerun's MLP search favored 25 epochs, while the final MLP retained the original 23-epoch setting.

## Experiment design

- **Data.** 32,000 development images and 8,000 held-out test images from a supplied PathMNIST subset. Each image is a 28 × 28 RGB tissue patch.
- **Tuning.** Eight configurations per model on a stratified 25,600 / 6,400 fit–validation split. The notebook ranks trials by validation macro-F1, then validation accuracy and model size.
- **Final refit.** The SVM uses standardisation and PCA with an RBF kernel. The MLP uses per-pixel normalisation and two hidden layers. The CNN uses two convolution and pooling blocks. Each final model trains on all 32,000 development images before test evaluation.

<details>
<summary>Explore the nine tissue classes</summary>

<img src="assets/tissue-class-examples.png" alt="Five training examples per tissue class, shown in nine labeled rows" width="780">

</details>

<details>
<summary>Inspect per-class errors</summary>

In the rerun, the CNN most often confused debris with cancer-associated stroma and stroma with smooth muscle. The SVM labeled 36% of normal mucosa patches as tumour epithelium.

<img src="assets/test-confusion-matrices.png" alt="Three row-normalised test confusion matrices for the SVM, MLP, and CNN" width="980">

[Download per-class precision, recall, and F1](benchmark/per-class-metrics.csv)

</details>

## Reproduce the study

Use Python 3.13 in a fresh virtual environment. From the repository root, download and extract the [exact study dataset](https://github.com/sharvilprabhudesai15/pathmnist-tissue-classification/releases/tag/v1.0.0) from the release assets.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
gh release download v1.0.0 --pattern 'pathmnist-study-data.zip'
unzip pathmnist-study-data.zip
shasum -a 256 -c Assignment2Data/SHA256SUMS
python -m notebook pathmnist-classification.ipynb
```

The archive adds `X_train.npy`, `y_train.npy`, `X_test.npy`, and `y_test.npy` under `Assignment2Data/`. Keep the notebook's working directory at the repository root.

- **Full experiment.** Run every cell in order. The verified CPU rerun took about 25½ minutes.
- **Final models only.** Run Setup and Sections 1–2, skip the three cells tagged `hyperparameter-search` in Section 3, and continue with Section 4.

The notebook writes metrics to `results/revised/` and plots to `figures/revised/`. The [recorded environment](benchmark/environment.json) lists the versions used for the results above.

## Dataset attribution

The archive contains the unchanged four arrays from the course-supplied subset of PathMNIST. This study uses its own supplied split, so its scores should be read in that context. PathMNIST is distributed under CC BY 4.0. [MedMNIST v2 dataset](https://medmnist.com/v2) · [Yang et al., 2023](https://doi.org/10.1038/s41597-022-01721-8) · [Kather et al., 2019](https://doi.org/10.1371/journal.pmed.1002730) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

This coursework evaluates patch-level classification on a single validation split. The arrays do not provide patient or slide IDs for a patient-level independence check.
