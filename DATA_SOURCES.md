# Demo data sources

This repository presents de-identified two-dimensional medical image slices and their corresponding segmentation visualizations for research and interface demonstration only. The outputs are not clinical diagnoses.

## ACDC cardiac samples

- Source dataset: [Automated Cardiac Diagnosis Challenge (ACDC)](https://www.creatis.insa-lyon.fr/Challenge/acdc/databases.html)
- Citation: Bernard O, Lalande A, Zotti C, et al. *Deep Learning Techniques for Automatic MRI Cardiac Multi-structures Segmentation and Diagnosis: Is the Problem Solved?* IEEE Transactions on Medical Imaging. 2018;37(11):2514–2525.
- Overlay legend: coral denotes the right ventricle (RV), gold denotes myocardium (MYO), and turquoise denotes the left ventricle (LV). The colored regions are model predictions, not manual ground-truth annotations.
- Website transformation: de-identified two-dimensional cine-MRI previews and their prediction overlays are shown for interface demonstration.

## Left atrial (LA) samples

- Source dataset: [Left Atrial Segmentation Challenge 2013: MRI testing](https://figshare.com/articles/dataset/Left_Atrial_Segmentation_Challenge_2013_MRI_testing/1492989)
- License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- Citation: Tobon-Gomez C, Geers AJ, Peters J, et al. *Benchmark for Algorithms Segmenting the Left Atrium From 3D CT and MRI Datasets*. IEEE Transactions on Medical Imaging. 2015;34(7):1460–1473.
- Website transformation: source volumes were converted into de-identified two-dimensional WebP previews for this interactive visualization.
- Overlay legend: turquoise denotes the predicted left atrium (LA). The colored region is a model prediction, not a manual ground-truth annotation.

## PROMISE12 prostate samples

- Source dataset: [PROMISE12 Challenge data](https://zenodo.org/records/8026660)
- Published subset: 10 paired MRI volumes, reference masks, and model predictions supplied for this demonstration.
- Website transformation: a representative annotated slice was selected from each volume and exported as a WebP preview. Original filenames, source volume headers, acquisition metadata, and case identifiers are not published.
- Public labels use sequential anonymous identifiers from `001` through `010`.
- Overlay legend: orange denotes the predicted prostate region. The colored region is a model prediction, not a manual ground-truth annotation.

## Brain tumor MRI samples

- Sources: [BraTS2020](https://www.med.upenn.edu/cbica/brats2020/data.html), [BraTS-Africa](https://www.cancerimagingarchive.net/collection/brats-africa/), and [UCSF-PDGM](https://www.cancerimagingarchive.net/collection/ucsf-pdgm/).
- Published subset: 20 de-identified two-dimensional FLAIR slices and their corresponding RS-UAS segmentation overlays, covering five dataset/backbone settings. Four representative samples are shown for each setting.
- Display settings: BraTS2020 with U-Net, SegResNet, and MedNeXt; BraTS-Africa with U-Net; UCSF-PDGM with U-Net.
- Website transformation: input slices are rotated to match the supplied overlay orientation and re-encoded as metadata-free lossless WebP files. Public labels use sequential anonymous case aliases and slice indices only.
- Metrics: case-level three-dimensional Mean, whole-tumor (WT), tumor-core (TC), and enhancing-tumor (ET) Dice values are supplied with the visualization bundle and are displayed to three decimal places. A class absent from both prediction and reference may have a Dice value of `1.000`.
- Overlay legend: green denotes WT, yellow denotes TC, and red denotes ET. These are nested RS-UAS model-prediction regions, not manual ground-truth annotations; inner regions are rendered over outer regions.
- Use conditions: BraTS2020 remains subject to its registered research data terms. BraTS-Africa and UCSF-PDGM require the dataset and TCIA citations specified by their collection pages. Public use should follow the applicable source terms.

## Use notice

All samples on the website are provided only to demonstrate the image-selection and segmentation-result interface. Do not use the displayed results as a substitute for professional medical judgment.
