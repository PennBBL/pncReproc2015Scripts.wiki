##Materials and methods
###Task-free/resting BOLD data from the Philadelphia Neurodevelopmental Cohort

##Overview

Task-free data were acquired for a total 1398 subjects aged between 8 and 21 ([Satterthwaite et al., 2014](https://www.ncbi.nlm.nih.gov/pubmed/23921101), [2016](https://www.ncbi.nlm.nih.gov/pubmed/25840117)). Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The final outputs of regional quantification and quality assessment are tabulated below:
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_glasserRestALFFValues.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_jlfRestALFFValues.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_glasserRestReHoValues.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_jlfRestReHoValues.csv
/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/n1601_summaryData/restbold/n1601_RestQAData.csv
```

##Acquisition

Task-free data were acquired on a Siemens Tim Trio 3T scanner with a 32-channel head receive coil. For each subject, approximately 6 minutes of functional data were acquired as BOLD-weighted timeseries (124 volumes; T<sub>R</sub> = 3000ms; T<sub>E</sub> = 32ms; FoV = 192 × 192mm; resolution 3mm isotropic). During the scan epoch, subjects were instructed to keep their eyes open and fixate on a white crosshair against a dark background. Prior to the scan session, a mock scanning session was conducted to acclimate subjects to the scan environment.

##Processing

Task-free data were processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an [XCP design file (.dsn)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/restbold/rsfc_cedric_xcp_201608231231.dsn).

The n-back processing pipeline was executed using the following XCP command:

`xcpEngine -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/restbold/rsfc_cedric_xcp_201608231231.dsn -m c`

The software environment for data processing is also presented here for reference:

```
▤▥ ▤▤▥▤▤ ▤▥ DEPENDENCY/ENVIRONMENT CHECK RESULTS ▥▤ ▤▤▥▤▤ ▥▤
▥▤ ▤▤▥▤▤ ▥▤                                      ▤▥ ▤▤▥▤▤ ▤▥

ANALYSIS: rsfc_cedric_xcp_20160823
 * Version AFNI_2011_12_21_1014
 * Version ANTs 34df7
 * Version FSL 5.0.8
 * Version ITK snap-3.4.0-beta
 * R version 3.2.3 (2015-12-10) -- "Wooden Christmas-Tree"
 * R scripting front-end version 3.2.3 (2015-12-10)
 ** ANTsR version      1.0 
 ** igraph version     1.0.1 
 ** optparse version   1.3.2 
 ** pracma version     1.9.3 
 ** signal version     0.7.6 
 * Version XCP Engine xcpEngine-v0.5.0-localrelease
 * FSLDIR=/share/apps/fsl/5.0.8
 * ANTSPATH=/data/joy/BBL/applications/ants_20151007/bin/
 * XCPEDIR=/data/joy/BBL/applications/xcpEngine
...Checking module-specific dependencies...
 * MATLAB version /share/apps/matlab/R2014b/bin/matlab
```

####Distortion correction

During echoplanar image acquisition, the magnetic field introduces artefactual distortions into the acquired image, resulting in artefactual compaction or expansion (warping) of certain image regions. These distortions can be problematic; for instance, they may reduce the quality of image registration. Using information in B0-weighted fieldmaps (acquired concurrently with the echoplanar sequence), it is possible to correct for these field-induced distortions and "unwarp" the acquired image. Preparation of fieldmaps is described [elsewhere](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps).

The XCP Engine's distortion-correction (`dico`) module is currently designed for internal (BBL) use only. It deploys an internal [BBL-only script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh), which itself enwraps FSL's [FUGUE](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE) utility. During the distortion correction procedure, an approximation of the temporal signal-to-noise ratio (tSNR) was computed using [3dTstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dTstat.html) as the ratio of mean voxelwise intensity over time ("signal") to the standard deviation of (detrended) voxelwise intensity over time ("noise").

####Preprocessing

Standard fMRI pre-processing steps were completed using the XCP Engine's `prestats` module. First, to allow time for equilibration of the magnetic field, the initial 4 volumes of the task-free scan were discarded and omitted from further processing, resulting in a 120-volume timeseries. Estimates of framewise and overall subject motion were obtained using [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) (Jenkinson et al., 2002) to realign all functional volumes to a selected reference. Brain voxels were identified and extracted using [BET](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET) (Jenkinson et al., 2005). Data were subsequently demeaned, and linear and quadratic trends were removed using a linear fit. Additionally, AFNI's [3dDespike](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dDespike.html) utility was used to identify intensity outliers on a voxelwise basis and to interpolate over these outliers.

####Coregistration

In order to enable ROI-based analyses and voxelwise standardisation across subjects, each subject's echoplanar image was registered first to the same subject's structural image and afterward to a common template space. This procedure entailed two sets of transforms: (1) a map between echoplanar and structural space, and (2) a map between structural and template space. The preparation of map (2) was handled by the [ANTs Cortical Thickness](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)) routine and is discussed elsewhere. Map (1) was generated by the XCP Engine's `coreg` module using the [boundary-based registration (BBR)](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT_BBR) metric in FLIRT ([Greve and Fischl, 2009](https://www.ncbi.nlm.nih.gov/pubmed/19573611)).

####Denoising: confound regression and motion effects

Subject movement during image acquisition introduces spurious variance into the BOLD timeseries; this artefact impacts subsequent estimates of functional connectivity ([Satterthwaite et al., 2012](https://www.ncbi.nlm.nih.gov/pubmed/22233733); [Power et al., 2012](https://www.ncbi.nlm.nih.gov/pubmed/22019881); [Van Dijk et al., 2012](https://www.ncbi.nlm.nih.gov/pubmed/21810475)). Unless it is appropriately accounted for, motion artefact can systematically bias results of functional connectivity analyses, for instance by introducing group differences that are then incorrectly attributed to imaging phenotypes. Motion artefact in PNC task-free data was modelled as a linear combination of 36 timeseries:

* 6 realignment parameters estimated during preprocessing (x-, y-, and z-translations, roll, pitch, yaw) (6)
* the mean timeseries in deep white matter (1 + 6 = 7)
* the mean timeseries in deep cerebrospinal fluid (1 + 7 = 8)
* the mean signal across the entire brain (global signal) (1 + 8 = 9)
* the first temporal derivative of the above timeseries (9 * 2 = 18)
* quadratic expansions of the above timeseries (18 * 2 = 36)

These nuisance timeseries were removed from the BOLD signal using a general linear model to estimate residuals. When combined with the voxelwise despiking procedure completed during preprocessing, this confound regression approach is among the most effective methods for attenuating motion-related noise (Ciric et al.). To ensure that the spectral content of the BOLD timeseries and nuisance regressors matched, temporal filtering of data was performed simultaneously with confound regression ([Hallquist et al., 2013](https://www.ncbi.nlm.nih.gov/pubmed/23747457)) using a passband of 0.01-0.08Hz (first-order Butterworth filter).

Furthermore, in order to ensure subjects that displayed inordinately high levels of motion (for which retrospective regression approaches may not be as effective) did not bias outcomes of further analyses, high-motion subjects were flagged for exclusion on the basis of two measures. First, _XXXX_ subjects were excluded from the sample because they exhibited an average framewise motion in excess of 0.20mm according to the mean relative RMS metric computed by MCFLIRT. Second, a further _XXXX_ subjects were excluded on the basis of excessive single-frame displacements: any subjects with more than _XXXX_ frames exhibiting over 0.25mm movement (relative RMS metric, MCFLIRT) were flagged for exclusion. This resulted in a total sample of _XXXX_ subjects that passed inclusion criteria on the basis of head motion.

####Regional homogeneity quantification

Voxelwise regional homogeneity ([ReHo; Zang et al., 2004](https://www.ncbi.nlm.nih.gov/pubmed/15110032)) is equivalent to [Kendall's coefficient of concordance](https://en.wikipedia.org/wiki/Kendall%27s_W) computed over the timeseries in each voxel's local neighbourhood. ReHo can thus be used as an estimate of the homogeneity of each neighbourhood's activation pattern. Because spatial smoothing intrinsically elevates ReHo estimates by elevating spatial autocorrelation, Kendall's W was computed only on unsmoothed data. Each voxel's neighbourhood was defined to include the 26 voxels adjoining its faces, edges, and vertices. The voxelwise homogeneity map was subsequently smoothed using a Gaussian kernel with FWHM of 6mm in [SUSAN](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/SUSAN) to improve the signal-to-noise ratio ([Smith and Brady, 1997](http://link.springer.com/article/10.1023/A:1007963824710)).

####Amplitude of low-frequency fluctuations quantification

Functional connectivity among brain regions is primarily attributable to correlations between low-frequency fluctuations in regional activation patterns. The voxelwise amplitude of low-frequency fluctuations ([ALFF; Zang et al., 2007](https://www.ncbi.nlm.nih.gov/pubmed/16919409)) was computed as the sum (discretised integral) over frequency bins in the low-frequency (0.01-0.08Hz) band of the voxelwise power spectrum, computed using a Fourier transform of the time-domain of the voxelwise signal. ALFF was calculated on data smoothed in [SUSAN](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/SUSAN) using a Gaussian-weighted kernel with 6mm FWHM([Smith and Brady, 1997](http://link.springer.com/article/10.1023/A:1007963824710)).

####Region of interest (ROI) analysis

Voxelwise ALFF and ReHo metrics were complemented using region of interest-based (ROI-wise) quantification of the voxelwise measures. Regions of interest were selected from a number of parcellations:

* [OASIS challenge labels](https://masi.vuse.vanderbilt.edu/workshop2012/index.php/Challenge_Labels) (generated for structural images using [joint-label fusion, JLF](https://www.ncbi.nlm.nih.gov/pubmed/22732662))
* Multimodal HCP ([Glasser et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/27437579))
* Task-free homogeneity ([Gordon et al., 2015](https://www.ncbi.nlm.nih.gov/pubmed/25316338))
* Lausanne atlas at scale 125 ([Cammoun et al., 2012](https://www.ncbi.nlm.nih.gov/pubmed/22001222))

For each parcellation, the mean derivative measures (ReHo and ALFF) were computed in each parcel. ROI-wise quantification of image derivatives was computed using the XCP Engine's `roiquant` module. All quantification was completed in the subject's functional space; the `roiquant` module deployed ANTs transformation scripts to move structural-space parcellations (such as JLF) and template-space parcellations (such as the multimodal Glasser parcellation) into functional space. As part of the quantification procedure, a check was performed to ensure that at least 50 percent of each (functional-space) region of interest contained brain tissue; regions of interest that failed to meet this criterion were assigned NA values for all derivative measures.

####Network analysis

For each parcellation detailed above, a connectome was computed across all parcels. The functional connectivity between any pair of brain regions was operationalised as the Pearson correlation coefficient between the mean activation timeseries extracted from those regions ([Biswal et al., 1995](https://www.ncbi.nlm.nih.gov/pubmed/8524021)). For each parcellation, a n x n adjacency matrix encoding the connectome was thus obtained, where n represents the total number of parcels in that parcellation. Multiresolution community detection was performed on all adjacency matrices thus obtained. Community detection was performed according to a generalisation of the Louvain heuristic ([Blondel et al., 2008](https://arxiv.org/abs/0803.0476); [Mucha et al., 2010](https://www.ncbi.nlm.nih.gov/pubmed/20466926)) using a consensus procedure over 1000 iterations.

####Normalisation

Both the primary image and all derivatives were normalised to a common [template](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) space, generated from a representative cohort of PNC subjects. The XCP Engine's `norm` module deploys ANTs-based diffeomorphic transforms to warp the subject's BOLD image into the conformation of the template, resulting in alignment of major neuroanatomical features across subjects.

####Voxelwise coverage assessment

Following the normalisation procedure, the quality of normalisation was assessed for all standardised brains using a voxelwise coverage metric. In brief, a number of _a priori_ control points were first specified in a manually generated mask. Control points were selected on the basis of their location near low-signal regions. Subsequently, the fraction of all control points included in each subject's normalised mask was computed. If any subject's normalised mask did not include all of the control points, then that subject was flagged for exclusion from a reduced voxelwise version of the imaging sample. Above the _XXXX_ subjects excluded from the main resting-state cohort on the basis of motion, a further _XXXX_ subjects were indentified for exclusion from voxelwise analyses in this manner. Thus, the final resting-state sample included a total _XXXX_ subjects, while the final voxelwise resting-state sample included a total _XXXX_ subjects.