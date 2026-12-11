A reproducible pipeline that compares bilateral hippocampal volume between 20 matched pairs of demented and non-demented adults from OASIS-2 (baseline visit only). It covers cohort matching, N4 bias-field correction, automated hippocampal segmentation with HippoDeep, volume extraction, segmentation quality control and paired statistics.

Author: Tryphaena Kuhuodu Ojei (BSc Anatomy, University of Port Harcourt)
Status: independent portfolio project. The work has not been peer reviewed.

Data are not included in this repository. OASIS-2 must be downloaded from the OASIS website under its data use terms. See Data and ethics.

Question

Is hippocampal volume lower in people with dementia than in matched non-demented controls, and does the difference survive adjustment for education, age and head size?

Design
Item	Choice
Dataset	OASIS-2 (longitudinal MRI), first visit (MR1) only, so the design is cross-sectional
Groups	Demented vs non-demented (control)
Matching	20 pairs, 1:1 nearest neighbour on sex (exact), age (within 4 years) and estimated total intracranial volume (eTIV)
Pre-processing	N4 bias-field correction (SimpleITK) on one scan per subject
Segmentation	HippoDeep (deep-learning hippocampal segmentation), left and right
Volumes	Voxel count x voxel volume; reported in mm3 and as % of eTIV
Quality control	Disconnected-component count, left-right asymmetry, within-group robust z-score, and visual review of every subject plus checks of flagged cases in 3D Slicer
Statistics	Paired t-test, Wilcoxon signed-rank, paired effect size (dz), Benjamini-Hochberg FDR, and a paired-difference regression adjusted for education, age and eTIV
Results

All differences are control minus demented. The main analysis has 19 pairs: one pair was excluded after visual QC because the demented subject's segmentation had clearly failed (left hippocampus in three fragments, strongly asymmetric), and that subject's matched control was removed with it.

Main analysis (19 pairs)

Measure	Difference	95% CI	p
Total hippocampal volume	1147 mm3	480 to 1815	0.0020
Left hippocampus	567 mm3	n/a	0.0017
Right hippocampus	580 mm3	n/a	0.0038
Asymmetry index	no difference	n/a	0.97
Effect size for total volume: dz = 0.83 (large). The Wilcoxon test agrees with the paired t-test. FDR-adjusted p-values are about 0.004 to 0.005.
Adjusted for education, age and eTIV (volume as % of eTIV): difference 0.054 percentage points (95% CI -0.004 to 0.111), p = 0.066. The direction and size of the effect hold, but the adjusted result does not reach conventional significance with this sample.

Sensitivity analyses

Version	Pairs	Raw p (paired t)	Adjusted effect, % eTIV (95% CI)	Adjusted p
All pairs	20	0.0011	0.061 (0.002 to 0.119)	0.043
Main (one failed pair removed)	19	0.0024	0.054 (-0.004 to 0.111)	0.066
Also removed a mildly under-segmented pair	18	0.0001	0.083 (0.030 to 0.135)	0.0045

The raw group difference is stable across all three versions. The adjusted p-value moves above and below 0.05 depending on which pairs are kept, so treat the adjusted result as suggestive and not conclusive.

Cognition (exploratory)

MMSE was analysed within each group, because a pooled correlation mostly restates the group difference. Demented group: rho = 0.41 (p = 0.078). Control group: rho = -0.28 (p = 0.24). Neither is significant.
Comparing CDR 0.5 (n = 15) with CDR 1.0 (n = 4) within the demented group gave p = 0.037. This is exploratory and fragile: it was 0.064 with 20 pairs and 0.046 with 18.
Limitations
Cross-sectional design. The data show that volume is lower in the demented group. They cannot show that atrophy occurred over time.
Education was not a matching variable. In the 19-pair sample, controls had about 15.2 years of education and demented participants about 12.7 (p = 0.015). The adjusted model accounts for this, but residual confounding is possible.
Small sample. With 19 pairs the confidence intervals are wide, and the adjusted result depends on which pairs are included.
Matching method. Matching is greedy. Features are standardised within each candidate pool, so distances are not strictly comparable across pairs. A maximum eTIV difference is defined in the code but not enforced. The cohort is kept as originally generated so the analysis stays reproducible.
Segmentation checks are partial. Every subject was reviewed on a single-slice montage, and flagged subjects were inspected in 3D Slicer. A few other flagged subjects were not inspected in 3D. The automated segmentation was not compared with manual tracing or a second tool, so absolute volumes may be biased.
One scan per subject. The first scan file found in each subject's raw folder was used. Averaging several scans would reduce noise.
Exploratory subgroup results (CDR, MMSE) were not planned in advance and should not be over-interpreted.
Repository contents
hippocampal_volumetry_reproducible.ipynb   full pipeline, one notebook
requirements.txt                           Python dependencies
.gitignore                                 blocks all data and subject-level files
README.md                                  this file

Everything under data/, work/, outputs/private/ and hippodeep_pytorch/ is git-ignored on purpose.

How to reproduce
Request and download OASIS-2 (MRI and the demographics spreadsheet) from the OASIS website, and accept its data use terms.
Place the files as described in the first cell of the notebook (data/).
Create an environment and install dependencies:
bash
pip install -r requirements.txt
Open the notebook. In the STAGES setting, switch stages on or off. Run N4 and HippoDeep on one or two subjects first, because they are the slowest steps.
The notebook stops after quality control so you can review the montage. Set the exclusions in EXCLUDE_PAIRS, then run the statistics stage.

The statistics stage runs on a volumes table alone. It does not need the scans.

Data and ethics
Data come from OASIS-2 (Open Access Series of Imaging Studies). Use is limited to non-commercial academic purposes, and no attempt may be made to identify participants.
This repository contains no OASIS data or derivatives: no scans, masks, N4 images, subject-level tables, QC images or subject-ID lists. Only code and aggregate results are shared.
Acknowledgement: Data were provided in part by OASIS-2: Longitudinal: Principal Investigators: D. Marcus, R. Buckner, J. Csernansky, J. Morris; P50 AG05681, P01 AG03991, P01 AG026276, R01 AG021910, P20 MH071616, U24 RR021382.
References
Fedorov, A. et al. (2012). 3D Slicer as an image computing platform for the Quantitative Imaging Network. Magnetic Resonance Imaging, 30(9), 1323-1341. https://doi.org/10.1016/j.mri.2012.05.001
Marcus, D. S. et al. (2010). Open access series of imaging studies: longitudinal MRI data in nondemented and demented older adults. Journal of Cognitive Neuroscience, 22(12), 2677-2684. https://doi.org/10.1162/jocn.2009.21407
Thyreau, B. et al. (2018). Segmentation of the hippocampus by transferring algorithmic knowledge for large cohort processing. Medical Image Analysis, 43, 214-228. https://doi.org/10.1016/j.media.2017.11.004 (code: https://github.com/bthyreau/hippodeep_pytorch, MIT licence)
Tustison, N. J. et al. (2010). N4ITK: improved N3 bias correction. IEEE Transactions on Medical Imaging, 29(6), 1310-1320. https://doi.org/10.1109/TMI.2010.2046908
Acknowledgements

The README and notebook were drafted with assistance from Claude (Anthropic) and reviewed and verified by the author.

Contact

Tryphaena Kuhuodu Ojei, Port Harcourt, Nigeria. Email: tkuhuodu194@uniport.edu.ng
