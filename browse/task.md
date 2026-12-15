# Browse by Task

[← Back to Home](../README.md)

## Classification

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [FIVES](../datasets/FIVES.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Age-related Macular Degeneration (AMD); Multi-disease<br>**Sample composition:** Diabetic Retinopathy: 200 images; Glaucoma: 200 images; AMD: 200 images; Normal controls: 200 images (800 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Image Quality Assessment; Classification | Open |
| [PAPILA](../datasets/PAPILA.md) | Fundus Photography | Healthy / Normal; Glaucoma | Classification; Segmentation | Open |
| [RFMiD](../datasets/RFMiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Age-related Macular Degeneration (AMD); Myopia; Other Retinal Disease; Multi-disease<br>**Sample composition:** Normal: 669 images; DR: 632; AMD: 169; myopia: 167; additional conditions present. Labels overlap and counts must not be summed; 46 normal/disease/marker categories, not 46 distinct diseases | **Primary task:** Multi-label retinal disease classification and normal/abnormal screening<br>Supported tasks: Classification; Disease Detection | Unknown |

## Disease Detection

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [RFMiD](../datasets/RFMiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Age-related Macular Degeneration (AMD); Myopia; Other Retinal Disease; Multi-disease<br>**Sample composition:** Normal: 669 images; DR: 632; AMD: 169; myopia: 167; additional conditions present. Labels overlap and counts must not be summed; 46 normal/disease/marker categories, not 46 distinct diseases | **Primary task:** Multi-label retinal disease classification and normal/abnormal screening<br>Supported tasks: Classification; Disease Detection | Unknown |

## Grading

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [GAMMA](../datasets/GAMMA.md) | Fundus Photography; OCT | Glaucoma | Grading; Segmentation; Localization | Unknown |
| [IDRiD](../datasets/IDRiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Diabetic Macular Edema | Grading; Segmentation; Localization | Unknown |
| [MAPLES-DR](../datasets/MAPLES-DR.md) | Fundus Photography | Diabetic Retinopathy; Diabetic Macular Edema<br>**Sample composition:** Regraded DR and macular edema labels with anatomical/lesion masks; derived from MESSIDOR, not 198 new independent acquisitions. Annotations public; original photographs require separate MESSIDOR access | **Primary task:** Retinal structure and lesion segmentation with DR/ME grading<br>Supported tasks: Segmentation; Grading | Request |
| [MESSIDOR](../datasets/MESSIDOR.md) | Fundus Photography | Diabetic Retinopathy; Diabetic Macular Edema<br>**Sample composition:** Retinopathy grades 0-3 and macular edema risk grades 0-2; grade 0 means no DR signs, not absence of all ocular/systemic disease. ME risk is based on hard exudates, not OCT-confirmed edema | **Primary task:** Diabetic retinopathy grading and macular edema risk assessment<br>Supported tasks: Grading | Request |

## Image Quality Assessment

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [FIVES](../datasets/FIVES.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Age-related Macular Degeneration (AMD); Multi-disease<br>**Sample composition:** Diabetic Retinopathy: 200 images; Glaucoma: 200 images; AMD: 200 images; Normal controls: 200 images (800 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Image Quality Assessment; Classification | Open |

## Localization

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [GAMMA](../datasets/GAMMA.md) | Fundus Photography; OCT | Glaucoma | Grading; Segmentation; Localization | Unknown |
| [HRF](../datasets/HRF.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Multi-disease<br>**Sample composition:** Healthy: 15 images; Diabetic Retinopathy: 15 images; Glaucoma: 15 images (45 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Localization | Open |
| [IDRiD](../datasets/IDRiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Diabetic Macular Edema | Grading; Segmentation; Localization | Unknown |

## Progression Prediction

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [GRAPE](../datasets/GRAPE.md) | Fundus Photography; Visual Field / Perimetry; OCT | Glaucoma | Segmentation; Progression Prediction | Open |

## Registration

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [FIRE](../datasets/FIRE.md) | Fundus Photography | Other<br>**Sample composition:** Hypertension-clinic cohort; disease-specific retinal diagnostic counts not provided; not a disease-classification benchmark | **Primary task:** Fundus image registration<br>Supported tasks: Registration | Open |

## Segmentation

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [CHASE_DB1](../datasets/CHASE_DB1.md) | Fundus Photography | <br>**Sample composition:** Both eyes of 14 schoolchildren; disease-specific diagnostic labels not established by the official dataset description | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation | Open |
| [DRIVE](../datasets/DRIVE.md) | Fundus Photography | Diabetic Retinopathy; Other Retinal Disease<br>**Sample composition:** Diabetes screening cohort: 33 images without DR signs; 7 abnormal cases, including non-DR changes; official summary and per-image descriptions differ | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation | Unknown |
| [FIVES](../datasets/FIVES.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Age-related Macular Degeneration (AMD); Multi-disease<br>**Sample composition:** Diabetic Retinopathy: 200 images; Glaucoma: 200 images; AMD: 200 images; Normal controls: 200 images (800 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Image Quality Assessment; Classification | Open |
| [GAMMA](../datasets/GAMMA.md) | Fundus Photography; OCT | Glaucoma | Grading; Segmentation; Localization | Unknown |
| [GRAPE](../datasets/GRAPE.md) | Fundus Photography; Visual Field / Perimetry; OCT | Glaucoma | Segmentation; Progression Prediction | Open |
| [HRF](../datasets/HRF.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Multi-disease<br>**Sample composition:** Healthy: 15 images; Diabetic Retinopathy: 15 images; Glaucoma: 15 images (45 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Localization | Open |
| [IDRiD](../datasets/IDRiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Diabetic Macular Edema | Grading; Segmentation; Localization | Unknown |
| [MAPLES-DR](../datasets/MAPLES-DR.md) | Fundus Photography | Diabetic Retinopathy; Diabetic Macular Edema<br>**Sample composition:** Regraded DR and macular edema labels with anatomical/lesion masks; derived from MESSIDOR, not 198 new independent acquisitions. Annotations public; original photographs require separate MESSIDOR access | **Primary task:** Retinal structure and lesion segmentation with DR/ME grading<br>Supported tasks: Segmentation; Grading | Request |
| [PAPILA](../datasets/PAPILA.md) | Fundus Photography | Healthy / Normal; Glaucoma | Classification; Segmentation | Open |
| [ROSE](../datasets/ROSE.md) | OCTA | Healthy / Normal; Other; Other Retinal Disease<br>**Sample composition:** ROSE-1: 26 subjects with Alzheimer's disease and 13 healthy controls; ROSE-2: 112 eyes with various macular diseases (diagnostic counts unspecified) | **Primary task:** Retinal vessel segmentation in en face OCTA images<br>Supported tasks: Segmentation | Request |
| [TJDR](../datasets/TJDR.md) | Fundus Photography; Ultra-Widefield Fundus (UWF) | Diabetic Retinopathy<br>**Sample composition:** DR lesion cohort; each image has at least one annotated lesion type: microaneurysms, hemorrhages, hard exudates or soft exudates. Labelme pixel-level annotations; distributed mask file format not independently verified | **Primary task:** Diabetic retinopathy lesion segmentation<br>Supported tasks: Segmentation | Open |

## Surgical Phase Recognition

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [Cataract-101](../datasets/Cataract-101.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Routine cataract surgery videos from four surgeons; phase-start annotations, surgeon IDs and experience levels; no claim of pixel-level instrument masks in the original dataset | **Primary task:** Cataract surgery phase recognition<br>Supported tasks: Surgical Phase Recognition; Temporal Localization | Open |

## Temporal Localization

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [Cataract-101](../datasets/Cataract-101.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Routine cataract surgery videos from four surgeons; phase-start annotations, surgeon IDs and experience levels; no claim of pixel-level instrument masks in the original dataset | **Primary task:** Cataract surgery phase recognition<br>Supported tasks: Surgical Phase Recognition; Temporal Localization | Open |

