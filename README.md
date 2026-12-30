# A Lesion–Context Audit of Grounding and Calibration in Pulmonary Ultrasound Classification

Code and summary results for the ICEEICT 2027 paper by Fateha Hossain Anushka and Md. Sazzadur Ahamed.

The study trains three ResNet-18 configurations on the PU2756 pulmonary ultrasound dataset and examines three things separately: discrimination, confidence calibration, and how far Grad-CAM maps overlap expert lesion masks.

- **ERM:** full images only.
- **DualView:** full images and primary-field views.
- **Consistency:** DualView plus a Jensen–Shannon consistency penalty.

## Main findings

- The models of the primary run (seed 2026) rank patients only modestly above chance (AUROC about 0.63 to 0.65). Retrained models and other architectures stayed between 0.62 and 0.68. The dataset authors report higher five-fold AUC, up to 0.695 for ConvNeXt-Tiny, with longer training (Section IV-A), so these models are not the strongest on PU2756.
- One training run suggested that Consistency raises calibration error. Five seeds did not support this: mean ECE was 0.067 for ERM and 0.068 for Consistency.
- With the original (`timm`) starting weights, Consistency placed more Grad-CAM peaks inside the lesion than ERM in all five seeds. The gain was absent with other ImageNet weights in ResNet-18, DenseNet-121 and EfficientNet-B0 (five seeds each).
- When the ultrasound field was estimated without lesion masks, the Consistency gain was smaller (two of three seeds). The masking result remained.
- An average lesion mask from other folds, which ignores the image, hit the lesion in 61.85% of patients. That is more than any trained model.
- PU2756 has no exact duplicate files. Of 37 similar image pairs, one shows the same image under two patient identifiers, in the same test fold but with opposite labels. Leaving both records out, without retraining, changed no model score in Tables II and IV to VIII by more than 0.001.

## Repository layout

```text
notebooks/
  1_original_study/   Data preparation, training of the 15 models of the primary run, masking and Grad-CAM
  2_revision/         Analyses and training runs added in response to peer review
results/              Summary tables and Fig. 2, sorted by notebook
requirements.txt      Python packages
CITATION.cff          Citation details
LICENSE               MIT licence for the code
```

## Original study

[`00_original_pipeline.ipynb`](notebooks/1_original_study/00_original_pipeline.ipynb) contains the original study in nine steps:

| Step | Content | Paper |
|---|---|---|
| 1 to 3 | Setup, data inventory, official folds | Section III-A |
| 4 | Six image views derived from the lesion masks | Section III-B |
| 5 | Training and evaluation of ERM and Consistency | Tables II, IV and V |
| 6 | Training and evaluation of DualView | Tables II, IV and V |
| 7 | Calibration | Table II |
| 8 | Masking controls | Table VI |
| 9 | Grad-CAM agreement with the lesion masks, also among correctly classified cases | Table VII, Section IV-C |

## Revision

The revision notebooks read the models and predictions of the original study. They were planned after the first reviews. Where they change a conclusion, the paper follows the newer result.

| Notebook | Content | Paper |
|---|---|---|
| [`01_reproduce_paper_tables`](notebooks/2_revision/01_reproduce_paper_tables.ipynb) | Full-image scores, paired intervals, AUROC by image view, bin counts and first version of the reliability diagram, the McNemar test and the Wilcoxon tests | Tables II, IV and V, Fig. 2, Sections IV-A and IV-B |
| [`02_dualview_gradcam`](notebooks/2_revision/02_dualview_gradcam.ipynb) | Grad-CAM for all three methods | Table VII |
| [`03_spatial_baselines`](notebooks/2_revision/03_spatial_baselines.ipynb) | Baseline maps that ignore the image: uniform, centred Gaussian, average lesion mask | Table VII |
| [`04_translated_mask_control`](notebooks/2_revision/04_translated_mask_control.ipynb) | Translated-mask control placed inside the ultrasound field | Section IV-B |
| [`04b_exact_fallback_count`](notebooks/2_revision/04b_exact_fallback_count.ipynb) | Exact number of fallbacks in the original control | Section IV-B |
| [`05_five_seeds`](notebooks/2_revision/05_five_seeds.ipynb) | Five seeds from the torchvision ImageNet weights | Table VIII |
| [`05b_five_seeds_original_code`](notebooks/2_revision/05b_five_seeds_original_code.ipynb) | Five seeds with the original training code and weights (`timm` `resnet18.a1_in1k`) | Table VIII |
| [`06_second_architecture`](notebooks/2_revision/06_second_architecture.ipynb) | DenseNet-121, first seed (2026) | Table VIII, through 08b |
| [`08_more_architectures`](notebooks/2_revision/08_more_architectures.ipynb) | EfficientNet-B0, first seed (2026), and DenseNet-121 seeds 2027 and 2028 | Table VIII, through 08b |
| [`08b_five_seeds_all_networks`](notebooks/2_revision/08b_five_seeds_all_networks.ipynb) | Remaining seeds for both networks, and the five-seed summary (2026 to 2030). It includes the seeds of 06 and 08 and is the source of the DenseNet-121 and EfficientNet-B0 rows. It also calculates the MCC of the primary run | Table VIII, Section IV-D, MCC in Table II |
| [`09_field_without_annotations`](notebooks/2_revision/09_field_without_annotations.ipynb) | Ultrasound field without lesion masks, first rule (largest region) | Sections III-B and IV-B |
| [`09b_field_without_annotations_revised`](notebooks/2_revision/09b_field_without_annotations_revised.ipynb) | Revised rule (brightest region). The first rule chose the wrong region in 27% of patients, often the scanner control panel | Sections III-B and IV-B |
| [`10_train_without_annotations`](notebooks/2_revision/10_train_without_annotations.ipynb) | DualView and Consistency trained with the field from notebook 09b | Table VIII |
| [`12_duplicate_image_check`](notebooks/2_revision/12_duplicate_image_check.ipynb) | Search for duplicate images, with a visual review of the similar pairs | Section III-A |
| [`13_duplicate_sensitivity`](notebooks/2_revision/13_duplicate_sensitivity.ipynb) | Scores without the one duplicate pair | Section III-A |
| [`14_figure2_and_duplicate_check`](notebooks/2_revision/14_figure2_and_duplicate_check.ipynb) | Final version of Fig. 2, with the same data as notebook 01 and larger labels. Repeats the check of notebook 13 for the MCC and for all five seeds of notebook 08b | Fig. 2, Section III-A |

The numbers match the names of the output files. Number 07 only collected files and number 11 only packed model files, so they are not included.

Some notebooks read the outputs of others: 03 reads 02, 08 reads 06, 08b reads 06 and 08, 09b reads 09, 10 reads 05b and 09b, 13 reads the outputs of 12 and of the earlier notebooks, and 14 reads 01, 08b and 12.

## Results

The summary tables are in [`results/`](results/README.md), with the paper table or section that each file supports.

## Saved outputs in the notebooks

The outputs shown in the notebooks come from the authors' own runs on PU2756. The revision was run from 27 to 29 December 2026. After the runs, the text and layout of the notebooks were tidied and a few parts not used in the paper were removed. The calculations were not changed. One patient identifier written in notebook 00 was replaced by code that finds the same record, the only one with an empty mask.

- Pictures that show scans or lesion masks are left out, because the dataset is not redistributed. This also applies to the average-mask plot in notebook 03.
- Notebook 12 has no saved output, because its output shows scans and patient identifiers. Its counts are in [`12_summary.csv`](results/12_duplicate_images/12_summary.csv).
- Notebook 14 is shown without saved output. The results of the authors' run are listed in [`results/`](results/README.md).
- Download messages, software warnings and the lines printed by removed code are left out.
- Notebook 00 worked through one model at a time, so its outputs show the last execution of each step together with the combined results. Steps 1 and 3 have no saved output, because their printed summary was shortened afterwards.

## Data

The dataset is not included. PU2756 is available from its authors:

- Paper: https://doi.org/10.1038/s41597-026-07715-0
- Data: https://doi.org/10.6084/m9.figshare.32672274

The notebooks expect these files in a Google Drive folder named `PU2756_research`:

```text
PU2756_research/
  images.zip
  masks.zip
  five_fold_split.xlsx
```

## Running environment

The notebooks were run in Google Colab. The revision used Python 3.13 and PyTorch 2.14.1, the versions in `requirements.txt`. The original study (notebook 00) was run earlier with PyTorch 2.11.0. Training (00, 05, 05b, 06, 08, 08b and 10) and the notebooks 02, 04 and 04b use a GPU; 01, 03, 09, 09b, 12, 13 and 14 run on a CPU. Notebook 00 comes first, because the others read its outputs. It trains or evaluates one model per execution of a run cell. Finished work is saved and skipped after a restart.

The original study uses `timm` 1.0.19, where `timm.create_model("resnet18", pretrained=True)` loads `resnet18.a1_in1k`. GPU training is not exactly repeatable, so retrained models give different scores. For example, the ECE of ERM was 0.0169 in the primary run and 0.0815 when seed 2026 was trained again (Section IV-D). This is why the paper reports five seeds.

Trained model weights are not included in this repository. They are available from the authors on request.

## Limits

This is research code from one dataset. It has had no external validation and must not be used for diagnosis.

## Licence

The code is released under the [MIT licence](LICENSE). The licence does not cover the PU2756 dataset, which belongs to its authors.
