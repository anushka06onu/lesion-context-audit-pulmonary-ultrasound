# Results

Summary results behind the paper, sorted by notebook. Each file name starts with the number of the notebook that wrote it. Tables and figures are numbered as in the revised paper.

Patient-level predictions and dataset images are not included. The notebooks recreate them from the PU2756 data.

## `00_original_study/`

Original study (the primary run), steps 7 to 9 of notebook 00. The files hold the values printed by the original run, with six decimals.

| File | Supports |
|---|---|
| [`00_calibration.csv`](00_original_study/00_calibration.csv) | ECE and Brier score in Table II |
| [`00_masking_controls.csv`](00_original_study/00_masking_controls.csv) | Table VI |
| [`00_gradcam_consistency_minus_erm.csv`](00_original_study/00_gradcam_consistency_minus_erm.csv) | Consistency and ERM scores in Table VII, and their difference |
| [`00_gradcam_summary.csv`](00_original_study/00_gradcam_summary.csv) | Peak hit among correctly classified cases, Section IV-C |

## `01_full_image_scores/`

Notebook 01.

| File | Supports |
|---|---|
| [`01_full_image_scores.csv`](01_full_image_scores/01_full_image_scores.csv) | Table II except MCC (see `08b_primary_run_mcc.csv`); accuracy in Table III, sensitivity and specificity in the text |
| [`01_paired_differences.csv`](01_full_image_scores/01_paired_differences.csv) | Table IV and the DualView minus ERM differences in Section IV-A |
| [`01_fold_auroc.csv`](01_full_image_scores/01_fold_auroc.csv) | Fold ranges in Section IV-A |
| [`01_view_auroc.csv`](01_full_image_scores/01_view_auroc.csv) | Table V |
| [`01_mcnemar.csv`](01_full_image_scores/01_mcnemar.csv) | McNemar test in Section IV-A, as printed by the notebook |
| [`01_wilcoxon_holm.csv`](01_full_image_scores/01_wilcoxon_holm.csv) | Wilcoxon tests with Holm adjustment in Section IV-B |
| [`01_reliability_bin_counts.csv`](01_full_image_scores/01_reliability_bin_counts.csv) | Bin counts in Fig. 2 |
| [`reliability.pdf`](01_full_image_scores/reliability.pdf) | First version of Fig. 2, with the same data |

## `02_gradcam_grounding/`

Notebook 02.

| File | Supports |
|---|---|
| [`02_gradcam_differences.csv`](02_gradcam_grounding/02_gradcam_differences.csv) | Paired differences in Table VII |
| [`02_peak_hit_by_fold.csv`](02_gradcam_grounding/02_peak_hit_by_fold.csv) | Fold differences in Section IV-C |
| [`02_checkpoint_identity.csv`](02_gradcam_grounding/02_checkpoint_identity.csv) | Check: each set of weights reproduces its own saved predictions |
| [`02_check_against_saved.csv`](02_gradcam_grounding/02_check_against_saved.csv) | Check: recomputed Grad-CAM scores agree with the saved ones |

## `03_spatial_baselines/`

Notebook 03.

| File | Supports |
|---|---|
| [`03_grounding_and_baselines.csv`](03_spatial_baselines/03_grounding_and_baselines.csv) | Scores in Table VII |
| [`03_model_minus_baseline.csv`](03_spatial_baselines/03_model_minus_baseline.csv) | Model minus baseline differences in Section IV-C |

## `04_translated_mask_control/`

Notebooks 04 and 04b.

| File | Supports |
|---|---|
| [`04b_exact_control.csv`](04_translated_mask_control/04b_exact_control.csv) | Exact fallback analysis in Section IV-B (169 of 2,755 patients used the fallback); the dilated-removal and translated-control AUROC also appear in Table VI |
| [`04_control_summary.csv`](04_translated_mask_control/04_control_summary.csv) | Field-restricted control in Section IV-B (last row) |

## `05_five_seeds/`

Notebooks 05 and 05b.

| File | Supports |
|---|---|
| [`05b_seed_metrics.csv`](05_five_seeds/05b_seed_metrics.csv) | Every seed, for both sets of ResNet-18 starting weights; ECE range of the ERM runs and, with `10_seed_metrics.csv`, number of ResNet-18 runs above the image centre in Section IV-D |
| [`05b_seed_mean_sd.csv`](05_five_seeds/05b_seed_mean_sd.csv) | Means and SDs in Table VIII |
| [`05b_seed_differences.csv`](05_five_seeds/05b_seed_differences.csv) | Seed counts in Table VIII and SDs in Sections IV-D and V |
| [`05b_seed2026_beside_original.csv`](05_five_seeds/05b_seed2026_beside_original.csv) | Primary run beside the retrained seed 2026, with ECE and mean confidence, Section IV-D |

## `06_densenet121/`

Notebook 06.

| File | Supports |
|---|---|
| [`06_densenet_scores.csv`](06_densenet121/06_densenet_scores.csv) | DenseNet-121 seed 2026, one of the five seeds in Table VIII |

## `08_more_architectures/`

Notebook 08: the first three DenseNet-121 seeds and the first EfficientNet-B0 seed. The paper uses the five-seed results in the next section, which include these runs.

| File | Content |
|---|---|
| [`08_scores.csv`](08_more_architectures/08_scores.csv) | Scores of these seeds |
| [`08_differences.csv`](08_more_architectures/08_differences.csv) | Paired differences within each seed |
| [`08_differences_across_seeds.csv`](08_more_architectures/08_differences_across_seeds.csv) | Differences across these seeds |

## `08b_five_seeds_all_networks/`

Notebook 08b: seeds 2026 to 2030 for DenseNet-121 and EfficientNet-B0, including the runs of notebooks 06 and 08.

| File | Supports |
|---|---|
| [`08b_mean_sd.csv`](08b_five_seeds_all_networks/08b_mean_sd.csv) | Means and SDs of the DenseNet-121 and EfficientNet-B0 rows in Table VIII |
| [`08b_differences_across_seeds.csv`](08b_five_seeds_all_networks/08b_differences_across_seeds.csv) | Seed counts of the same rows |
| [`08b_scores.csv`](08b_five_seeds_all_networks/08b_scores.csv) | Every seed; highest peak hit and number of runs above the image centre in Section IV-D |
| [`08b_differences.csv`](08b_five_seeds_all_networks/08b_differences.csv) | Paired differences within each seed; the intervals are not in the paper |
| [`08b_primary_run_mcc.csv`](08b_five_seeds_all_networks/08b_primary_run_mcc.csv) | MCC in Table II |

## `09_field_without_annotations/`

Notebook 09.

| File | Supports |
|---|---|
| [`09_field_agreement.csv`](09_field_without_annotations/09_field_agreement.csv) | First rule, Sections III-B and IV-B: agreement with the original field. This rule chose the wrong region in 750 of 2,755 patients, often the scanner control panel |
| [`09_field_view_auroc.csv`](09_field_without_annotations/09_field_view_auroc.csv) | First rule, Section IV-B: the primary-run models on the new field view |

## `09b_revised_field_rule/`

Notebook 09b.

| File | Supports |
|---|---|
| [`09b_field_agreement.csv`](09b_revised_field_rule/09b_field_agreement.csv) | Sections III-B and IV-B: agreement of both rules with the original field |
| [`09b_field_view_auroc.csv`](09b_revised_field_rule/09b_field_view_auroc.csv) | Section IV-B: the primary-run models on the field view under each rule |
| [`09b_control_summary.csv`](09b_revised_field_rule/09b_control_summary.csv) | Section IV-B: field-restricted control under the revised rule. The original field gives 2,042 patients here and 2,064 in notebook 04, because this notebook rebuilds the field from the full-size images |

## `10_training_without_annotations/`

Notebook 10.

| File | Supports |
|---|---|
| [`10_seed_metrics.csv`](10_training_without_annotations/10_seed_metrics.csv) | Every seed; seed counts for the annotation-free field in Table VIII |
| [`10_seed_mean_sd.csv`](10_training_without_annotations/10_seed_mean_sd.csv) | Means and SDs for the annotation-free field in Table VIII, and the same seeds with the original field in Section IV-D |

## `12_duplicate_images/`

Notebooks 12, 13 and 14.

| File | Supports |
|---|---|
| [`12_summary.csv`](12_duplicate_images/12_summary.csv) | Section III-A: number of images, exact duplicates and similar pairs |
| [`13_duplicate_sensitivity.csv`](12_duplicate_images/13_duplicate_sensitivity.csv) | Section III-A: every score with all patients and without the duplicate pair. The table numbers inside this file are one lower than in the paper (its Table I is Table II in the paper), because a related-work table was added after the run. It was run before notebook 08b, so it covers only the earlier seeds of DenseNet-121 and EfficientNet-B0; the next file covers all five |
| [`14_duplicate_sensitivity_five_seeds.csv`](12_duplicate_images/14_duplicate_sensitivity_five_seeds.csv) | Section III-A: the same check for the MCC in Table II and for the DenseNet-121 and EfficientNet-B0 rows of Table VIII with five seeds. The largest change is 0.0005 and no seed count changes. Table numbers are those of the paper |

## `14_reliability_diagram/`

Notebook 14.

| File | Supports |
|---|---|
| [`14_reliability.pdf`](14_reliability_diagram/14_reliability.pdf) | Fig. 2 |

## Reading the files

- **Metrics:** `pointing_game` is the peak hit, `lesion_energy_ratio` is the lesion energy, and `top20_iou` is the IoU.
- **Image views:** `interface_suppressed` is the primary field and `interface_only` is the area outside it.
- **Intervals:** `ci_low` and `ci_high` are paired 95% bootstrap limits over patients. They do not include variation between training runs.
- **Starting weights:** `timm a1_in1k (original code)` is the set used by the primary run (timm weights in the paper). `torchvision IMAGENET1K_V1 (notebook 05)` is the second set.
- **Rounding:** the paper takes each difference between scores rounded to four decimals, so its last digit can differ from these files by one.

## Not in this folder

- **Table I:** it summarises related work and has no results from this study.
- **Table III:** the ConvNeXt-Tiny row comes from the cited dataset paper, and the other published rows come from the cited SEED-Net paper. The AUC values of the dataset paper in Section IV-A are also not in this folder.

## Numbers in the text without their own file

- **Fallback overlap of 79.1% (Section IV-B):** printed by notebook 04b.
- **Position of the average-mask peak (Section IV-C):** printed by notebook 03 for each fold, as row and column in the 224 × 224 image.
- **724 and 544 peak hits (Section IV-C):** the peak-hit shares in `03_grounding_and_baselines.csv` multiplied by 2,755 patients.
- **691 patients without a valid position (Section V):** 2,755 minus the 2,064 patients in `04_control_summary.csv`. Their larger lesion area comes from the patient-level file of notebook 04 and the lesion masks, which are not included.
- **Class counts per fold (Section III-A):** from `five_fold_split.xlsx` in the dataset, read in step 3 of notebook 00.
