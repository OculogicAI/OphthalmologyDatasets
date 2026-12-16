# Browse by Task

[← Back to Home](../README.md)

## Classification

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [FIVES](../datasets/FIVES.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Age-related Macular Degeneration (AMD); Multi-disease<br>**Sample composition:** Diabetic Retinopathy: 200 images; Glaucoma: 200 images; AMD: 200 images; Normal controls: 200 images (800 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Image Quality Assessment; Classification | Open |
| [OCTDL](../datasets/OCTDL.md) | OCT | Healthy / Normal; Age-related Macular Degeneration (AMD); Diabetic Macular Edema; Other Retinal Disease; Multi-disease<br>**Sample composition:** AMD: 1231 images; DME: 147; ERM: 155; Normal: 332; retinal artery occlusion: 22; retinal vein occlusion: 101; vitreomacular interface disease: 76 (2064 total). Includes demographic/acquisition metadata; no segmentation masks claimed | **Primary task:** Retinal disease classification from OCT B-scans<br>Supported tasks: Classification | Open |
| [OCTID](../datasets/OCTID.md) | OCT | Healthy / Normal; Age-related Macular Degeneration (AMD); Diabetic Retinopathy; Other Retinal Disease; Multi-disease<br>**Sample composition:** Normal, macular hole, AMD, central serous retinopathy and DR. Layer delineations apply only to 25 normal images and are supplied as MAT coordinates (Other); no disease-wide pixel-mask ground truth claimed. Year refers to the 2018 preprint | **Primary task:** OCT disease classification; retinal layer segmentation on the annotated normal subset<br>Supported tasks: Classification; Segmentation | Unknown |
| [PALM](../datasets/PALM.md) | Fundus Photography | Pathologic Myopia; Retinal Detachment; Other Retinal Disease<br>**Sample composition:** Pathologic myopia versus non-PM; non-PM is not equivalent to healthy. Includes optic-disc masks, fovea coordinates, patchy atrophy and retinal detachment masks. Year denotes the 2019 challenge; current scope follows the 2024 annotated release, not only the originally labelled training set | **Primary task:** Pathologic myopia classification with optic-disc/lesion segmentation and fovea localization<br>Supported tasks: Classification; Segmentation; Localization | Open |
| [PAPILA](../datasets/PAPILA.md) | Fundus Photography | Healthy / Normal; Glaucoma | Classification; Segmentation | Open |
| [REFUGE](../datasets/REFUGE.md) | Fundus Photography | Glaucoma; Healthy / Normal; Diabetic Retinopathy; Myopia; Multi-disease; Other<br>**Sample composition:** Glaucoma: 120 images; non-glaucoma: 1080. The latter includes healthy, DR, myopia and megalopapillae cases, with no disease-specific counts verified. The clinical target label is glaucoma/non-glaucoma, not a fully healthy/abnormal classification | **Primary task:** Glaucoma classification and optic-disc/cup segmentation; optional fovea localization<br>Supported tasks: Classification; Segmentation; Localization | Unknown |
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

## Irregularity Detection

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [Cataract-1K](../datasets/Cataract-1K.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Cataract surgery; anatomy/instrument polygon annotations (Other) in Supervisely JSON and COCO, with mask-conversion code and COCO boxes. Irregularity subsets cover pupil reaction and IOL rotation. Task annotations cover subsets, not all 1000 videos | **Primary task:** Cataract surgical workflow analysis, scene segmentation and irregularity detection<br>Supported tasks: Surgical Phase Recognition; Temporal Localization; Segmentation; Object Detection; Irregularity Detection | Unknown |

## Localization

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [GAMMA](../datasets/GAMMA.md) | Fundus Photography; OCT | Glaucoma | Grading; Segmentation; Localization | Unknown |
| [HRF](../datasets/HRF.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Multi-disease<br>**Sample composition:** Healthy: 15 images; Diabetic Retinopathy: 15 images; Glaucoma: 15 images (45 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Localization | Open |
| [IDRiD](../datasets/IDRiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Diabetic Macular Edema | Grading; Segmentation; Localization | Unknown |
| [PALM](../datasets/PALM.md) | Fundus Photography | Pathologic Myopia; Retinal Detachment; Other Retinal Disease<br>**Sample composition:** Pathologic myopia versus non-PM; non-PM is not equivalent to healthy. Includes optic-disc masks, fovea coordinates, patchy atrophy and retinal detachment masks. Year denotes the 2019 challenge; current scope follows the 2024 annotated release, not only the originally labelled training set | **Primary task:** Pathologic myopia classification with optic-disc/lesion segmentation and fovea localization<br>Supported tasks: Classification; Segmentation; Localization | Open |
| [REFUGE](../datasets/REFUGE.md) | Fundus Photography | Glaucoma; Healthy / Normal; Diabetic Retinopathy; Myopia; Multi-disease; Other<br>**Sample composition:** Glaucoma: 120 images; non-glaucoma: 1080. The latter includes healthy, DR, myopia and megalopapillae cases, with no disease-specific counts verified. The clinical target label is glaucoma/non-glaucoma, not a fully healthy/abnormal classification | **Primary task:** Glaucoma classification and optic-disc/cup segmentation; optional fovea localization<br>Supported tasks: Classification; Segmentation; Localization | Unknown |

## Object Detection

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [Cataract-1K](../datasets/Cataract-1K.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Cataract surgery; anatomy/instrument polygon annotations (Other) in Supervisely JSON and COCO, with mask-conversion code and COCO boxes. Irregularity subsets cover pupil reaction and IOL rotation. Task annotations cover subsets, not all 1000 videos | **Primary task:** Cataract surgical workflow analysis, scene segmentation and irregularity detection<br>Supported tasks: Surgical Phase Recognition; Temporal Localization; Segmentation; Object Detection; Irregularity Detection | Unknown |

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
| [Cataract-1K](../datasets/Cataract-1K.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Cataract surgery; anatomy/instrument polygon annotations (Other) in Supervisely JSON and COCO, with mask-conversion code and COCO boxes. Irregularity subsets cover pupil reaction and IOL rotation. Task annotations cover subsets, not all 1000 videos | **Primary task:** Cataract surgical workflow analysis, scene segmentation and irregularity detection<br>Supported tasks: Surgical Phase Recognition; Temporal Localization; Segmentation; Object Detection; Irregularity Detection | Unknown |
| [CHASE_DB1](../datasets/CHASE_DB1.md) | Fundus Photography | <br>**Sample composition:** Both eyes of 14 schoolchildren; disease-specific diagnostic labels not established by the official dataset description | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation | Open |
| [DRIVE](../datasets/DRIVE.md) | Fundus Photography | Diabetic Retinopathy; Other Retinal Disease<br>**Sample composition:** Diabetes screening cohort: 33 images without DR signs; 7 abnormal cases, including non-DR changes; official summary and per-image descriptions differ | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation | Unknown |
| [FIVES](../datasets/FIVES.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Age-related Macular Degeneration (AMD); Multi-disease<br>**Sample composition:** Diabetic Retinopathy: 200 images; Glaucoma: 200 images; AMD: 200 images; Normal controls: 200 images (800 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Image Quality Assessment; Classification | Open |
| [GAMMA](../datasets/GAMMA.md) | Fundus Photography; OCT | Glaucoma | Grading; Segmentation; Localization | Unknown |
| [GRAPE](../datasets/GRAPE.md) | Fundus Photography; Visual Field / Perimetry; OCT | Glaucoma | Segmentation; Progression Prediction | Open |
| [HRF](../datasets/HRF.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Glaucoma; Multi-disease<br>**Sample composition:** Healthy: 15 images; Diabetic Retinopathy: 15 images; Glaucoma: 15 images (45 total) | **Primary task:** Retinal vessel segmentation<br>Supported tasks: Segmentation; Localization | Open |
| [IDRiD](../datasets/IDRiD.md) | Fundus Photography | Healthy / Normal; Diabetic Retinopathy; Diabetic Macular Edema | Grading; Segmentation; Localization | Unknown |
| [MAPLES-DR](../datasets/MAPLES-DR.md) | Fundus Photography | Diabetic Retinopathy; Diabetic Macular Edema<br>**Sample composition:** Regraded DR and macular edema labels with anatomical/lesion masks; derived from MESSIDOR, not 198 new independent acquisitions. Annotations public; original photographs require separate MESSIDOR access | **Primary task:** Retinal structure and lesion segmentation with DR/ME grading<br>Supported tasks: Segmentation; Grading | Request |
| [OCTID](../datasets/OCTID.md) | OCT | Healthy / Normal; Age-related Macular Degeneration (AMD); Diabetic Retinopathy; Other Retinal Disease; Multi-disease<br>**Sample composition:** Normal, macular hole, AMD, central serous retinopathy and DR. Layer delineations apply only to 25 normal images and are supplied as MAT coordinates (Other); no disease-wide pixel-mask ground truth claimed. Year refers to the 2018 preprint | **Primary task:** OCT disease classification; retinal layer segmentation on the annotated normal subset<br>Supported tasks: Classification; Segmentation | Unknown |
| [PALM](../datasets/PALM.md) | Fundus Photography | Pathologic Myopia; Retinal Detachment; Other Retinal Disease<br>**Sample composition:** Pathologic myopia versus non-PM; non-PM is not equivalent to healthy. Includes optic-disc masks, fovea coordinates, patchy atrophy and retinal detachment masks. Year denotes the 2019 challenge; current scope follows the 2024 annotated release, not only the originally labelled training set | **Primary task:** Pathologic myopia classification with optic-disc/lesion segmentation and fovea localization<br>Supported tasks: Classification; Segmentation; Localization | Open |
| [PAPILA](../datasets/PAPILA.md) | Fundus Photography | Healthy / Normal; Glaucoma | Classification; Segmentation | Open |
| [REFUGE](../datasets/REFUGE.md) | Fundus Photography | Glaucoma; Healthy / Normal; Diabetic Retinopathy; Myopia; Multi-disease; Other<br>**Sample composition:** Glaucoma: 120 images; non-glaucoma: 1080. The latter includes healthy, DR, myopia and megalopapillae cases, with no disease-specific counts verified. The clinical target label is glaucoma/non-glaucoma, not a fully healthy/abnormal classification | **Primary task:** Glaucoma classification and optic-disc/cup segmentation; optional fovea localization<br>Supported tasks: Classification; Segmentation; Localization | Unknown |
| [ROSE](../datasets/ROSE.md) | OCTA | Healthy / Normal; Other; Other Retinal Disease<br>**Sample composition:** ROSE-1: 26 subjects with Alzheimer's disease and 13 healthy controls; ROSE-2: 112 eyes with various macular diseases (diagnostic counts unspecified) | **Primary task:** Retinal vessel segmentation in en face OCTA images<br>Supported tasks: Segmentation | Request |
| [TJDR](../datasets/TJDR.md) | Fundus Photography; Ultra-Widefield Fundus (UWF) | Diabetic Retinopathy<br>**Sample composition:** DR lesion cohort; each image has at least one annotated lesion type: microaneurysms, hemorrhages, hard exudates or soft exudates. Labelme pixel-level annotations; distributed mask file format not independently verified | **Primary task:** Diabetic retinopathy lesion segmentation<br>Supported tasks: Segmentation | Open |

## Surgical Phase Recognition

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [Cataract-101](../datasets/Cataract-101.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Routine cataract surgery videos from four surgeons; phase-start annotations, surgeon IDs and experience levels; no claim of pixel-level instrument masks in the original dataset | **Primary task:** Cataract surgery phase recognition<br>Supported tasks: Surgical Phase Recognition; Temporal Localization | Open |
| [Cataract-1K](../datasets/Cataract-1K.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Cataract surgery; anatomy/instrument polygon annotations (Other) in Supervisely JSON and COCO, with mask-conversion code and COCO boxes. Irregularity subsets cover pupil reaction and IOL rotation. Task annotations cover subsets, not all 1000 videos | **Primary task:** Cataract surgical workflow analysis, scene segmentation and irregularity detection<br>Supported tasks: Surgical Phase Recognition; Temporal Localization; Segmentation; Object Detection; Irregularity Detection | Unknown |

## Temporal Localization

| Dataset | Modality | Disease | Task | Access |
|---|---|---|---|---|
| [Cataract-101](../datasets/Cataract-101.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Routine cataract surgery videos from four surgeons; phase-start annotations, surgeon IDs and experience levels; no claim of pixel-level instrument masks in the original dataset | **Primary task:** Cataract surgery phase recognition<br>Supported tasks: Surgical Phase Recognition; Temporal Localization | Open |
| [Cataract-1K](../datasets/Cataract-1K.md) | Surgical Microscopy | Cataract<br>**Sample composition:** Cataract surgery; anatomy/instrument polygon annotations (Other) in Supervisely JSON and COCO, with mask-conversion code and COCO boxes. Irregularity subsets cover pupil reaction and IOL rotation. Task annotations cover subsets, not all 1000 videos | **Primary task:** Cataract surgical workflow analysis, scene segmentation and irregularity detection<br>Supported tasks: Surgical Phase Recognition; Temporal Localization; Segmentation; Object Detection; Irregularity Detection | Unknown |

