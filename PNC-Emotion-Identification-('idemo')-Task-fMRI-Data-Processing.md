## Materials and methods
### Emotion Identification BOLD imaging data from the Philadelphia Neurodevelopmental Cohort

## Overview
BOLD imaging data were acquired during the emotion identification task for subjects aged between 8 and 21; this task was based on the Penn Emotion Identification task described [here](http://www.sciencedirect.com/science/article/pii/S0165027009006153). For the original application to imaging data including task design, please cite [this paper](http://www.sciencedirect.com/science/article/pii/S0006899307026534). One prior PNC report has used this data--[Wolf et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4581844/) Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The processing output directory for this pipeline is

`/data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/`

## Acquisition
Acquisition is described on this paper: [(Satterthwaite et al., 2014)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3947233/)

## Processing
Emotional Identification task data was processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an [XCP design file (.dsn)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_DesignFile_2016dec15.dsn).

The idemo processing pipeline was executed using the following XCP command:
`xcpEngine -d /data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingIdemo/designFiles/idemo_201610.dsn -m c`

#### Distortion correction

During echoplanar image acquisition, the magnetic field introduces artefactual distortions into the acquired image, resulting in artefactual compaction or expansion (warping) of certain image regions. These distortions can be problematic; for instance, they may reduce the quality of image registration. Using information in B0-weighted fieldmaps (acquired concurrently with the echoplanar sequence), it is possible to correct for these field-induced distortions and "unwarp" the acquired image. Preparation of fieldmaps is described [elsewhere](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps).

The XCP Engine's distortion-correction (`dico`) module is currently designed for internal (BBL) use only. It deploys an internal [BBL-only script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh), which itself enwraps FSL's [FUGUE](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE) utility. During the distortion correction procedure, an approximation of the temporal signal-to-noise ratio (tSNR) was computed using [3dTstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dTstat.html) as the ratio of mean voxelwise intensity over time ("signal") to the standard deviation of (detrended) voxelwise intensity over time ("noise").

#### Preprocessing and task modelling

Standard fMRI pre-processing steps were completed using FSL's [FEAT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT), which was deployed by the XCP Engine's `task` module. First, to allow time for equilibration of the magnetic field, the initial 6 volumes of the task-free scan were discarded and omitted from further processing, resulting in a 225-volume timeseries. Retrospective rigid realignment of all functional volumes to a selected reference was performed using [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) (Jenkinson et al., 2002). Brain voxels were identified and extracted using [BET](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET) (Jenkinson et al., 2005). A temporal filter was applied with a high-pass cutoff of 0.01Hz. Next, images were spatially filtered in [SUSAN](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/SUSAN) using a Gaussian kernel of FWHM 6mm ([Smith and Brady, 1997](http://link.springer.com/article/10.1023/A:1007963824710)).

At this stage, in order to ensure subjects that displayed inordinately high levels of motion (for which retrospective regression approaches may not be as effective) did not bias outcomes of further analyses, high-motion subjects were flagged for exclusion on the basis of two measures. First, subjects were excluded from the sample because they exhibited an average framewise motion in excess of 0.50mm according to the mean relative RMS metric computed by MCFLIRT. Second, additional subjects were flagged for exclusion on the basis of maximal framewise movement in excess of 6mm (relative RMS metric, MCFLIRT).

The effects of task stimuli on the BOLD signal were computed using a general linear model as implemented in [FILM](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FEAT/UserGuide#FILM_General_Linear_Model) with correction for local spatial autocorrelations. Thus, estimates of the contributions of each task stimulus were obtained as parameter (beta) weights. Also included as covariates in the linear model were 24 estimates of subject motion obtained from the MCFLIRT procedure. Next, contrasts of these estimates (CoPEs) were obtained, as were estimates of the error in these estimates (varCoPEs). The estimated contrasts were then converted to percent changes in the BOLD signal to enable comparison across subjects.

Contrasts obtained were as follows:
* CoPE1 : Task
* CoPE2 : AllEmo
* CoPE3 : Happy
* CoPE4 : Sad
* CoPE5 : Angry
* CoPE6 : Fear
* CoPE7 : Neutral
* CoPE8 : Happy > Neutral
* CoPE9 : Sad > Neutral
* CoPE10 : Angry > Neutral
* CoPE11 : Fear > Neutral
* CoPE12 : Threat (Angry + Fear)
* CoPE13 : Non-Threat (Happy + Sad)
* CoPE14 : Threat > NonThreat
* CoPE15 : Threat > Happy

The [task design file (.fsf)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingIdemo/designFiles/idemo.fsf) is located here:
`/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingIdemo/designFiles/idemo.fsf`

#### Coregistration
In order to enable ROI-based analyses and voxelwise standardisation across subjects, each subject's echoplanar image was registered first to the same subject's structural image and afterward to a common template space. This procedure entailed two sets of transforms: (1) a map between echoplanar and structural space, and (2) a map between structural and template space. The preparation of map (2) was handled by the [ANTs Cortical Thickness](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)) routine and is discussed elsewhere. Map (1) was generated by the XCP Engine's `coreg` module using the [boundary-based registration (BBR)](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FLIRT_BBR) metric in FLIRT ([Greve and Fischl, 2009](https://www.ncbi.nlm.nih.gov/pubmed/19573611)).

#### Region of interest (ROI) analysis

Voxelwise signal change metrics were complemented using region of interest-based (ROI-wise) quantification of the voxelwise measures. Regions of interest were selected from a number of parcellations:

* [OASIS challenge labels](https://masi.vuse.vanderbilt.edu/workshop2012/index.php/Challenge_Labels) (generated for structural images using [joint-label fusion, JLF](https://www.ncbi.nlm.nih.gov/pubmed/22732662))
* Multimodal HCP ([Glasser et al., 2016](https://www.ncbi.nlm.nih.gov/pubmed/27437579))
* Task-free homogeneity ([Gordon et al., 2015](https://www.ncbi.nlm.nih.gov/pubmed/25316338))

For each parcellation, the mean estimates of signal change were computed in each parcel. ROI-wise quantification of image derivatives was computed using the XCP Engine's `roiquant` module. All quantification was completed in the subject's functional space; the `roiquant` module deployed ANTs transformation scripts to move structural-space parcellations (such as JLF-derived labels) and template-space parcellations (such as the multimodal Glasser parcellation) into functional space. As part of the quantification procedure, a check was performed to ensure that at least 50 percent of each (functional-space) region of interest contained brain tissue; regions of interest that failed to meet this criterion were assigned NA values for all signal change measures. This coercion to NA was applied for a total 2 subjects.

At last all the roi values were created together using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingIdemo/scripts/generateIdemoROIValues.R)

#### Normalisation

Both the primary image and all derivatives were normalised to a common [template](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) space, generated from a representative cohort of PNC subjects. The XCP Engine's `norm` module deploys ANTs-based diffeomorphic transforms to warp the subject's BOLD image into the conformation of the template, resulting in alignment of major neuroanatomical features across subjects. Following normalisation, additional subjects were flagged for exclusion on the basis of aberrant activation patterns.

#### Voxelwise coverage assessment

Following the normalisation procedure, the quality of normalisation was assessed for all standardised brains using a voxelwise coverage metric. In brief, a number of _a priori_ control points were first specified in a manually generated mask. Control points were selected on the basis of their location near low-signal regions. Subsequently, the fraction of all control points included in each subject's normalised mask was computed. If any subject's normalised mask did not include all of the control points, then that subject was flagged for exclusion from a reduced voxelwise version of the imaging sample.

## Longitudinal Processing

Following processing of the 1,601 sample, additional longitudinal data was processed using the pipeline described above.  We arrived to the final longitudinal sample (805 subjects) using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/checkIdemoRawData.sh). We used the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_generateCohortFile_2016Dec15.sh) to generate the cohort file that was passed to the XCP Pipeline. This is the [design file](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_DesignFile_2016dec15.dsn) that was used to process the data. 

At all the roi values and QA values from the 2,416 sample are located here:

`/data/joy/BBL/projects/pncReproc2015/idemo/goReprocessingLongitudinalVals/dataRelease`

were created together using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416_idemo815_generateROIvals.R)


# Methods section boilerplate

_Emotion Identification Task_

As previously described (Loughead et al., 2008; Satterthwaite et al., 2011; Wolf et al., 2015), the emotion identification task employed a fast event-related design with a jittered inter-stimulus interval.  Subjects viewed 60 faces displaying neutral, happy, sad, angry, or fearful expressions, and were asked to label the emotion displayed.  Stimuli construction and validation are detailed elsewhere (Gur et al., 2002).  Briefly, the stimuli were color photographs of actors (50% female) who volunteered to participate in a study on emotion. They were coached by professional directors to express a range of facial expressions. For the present task, a subset of intense expressions was selected based on high degree of accurate identification (80%) by raters.  Each face was displayed for 5.5 seconds followed by a variable ISI of 0.5 to 18.5 seconds, during which a complex crosshair (matched the faces’ perceptual qualities) was displayed.  Total task duration was 10.5 minutes.  


_Image Acquisition_

Image acquisition was as previously detailed (Satterhwaite et al., 2014; Satterthwaite et al., 2015). All data were acquired on the same scanner (Siemens Tim Trio 3 Tesla, Erlangen, Germany; 32 channel head coil) using the same imaging sequences. Blood oxygen level dependent (BOLD) fMRI was acquired using a whole-brain, single-shot, multi-slice, gradient-echo (GE) echoplanar (EPI) sequence over 210 volumes with the following parameters: TR/TE=3000/32 ms, flip=90°, FOV=192x192 mm, matrix=64X64, slice thickness/gap =3mm/0mm.  The resulting nominal voxel size was 3.0x3.0x3.0mm.  Prior to timeseries acquisition, a magnetization-prepared, rapid acquisition gradient-echo (MPRAGE) T1-weighted image (TR 1810 ms, TE 3.51 ms, FOV 180x240 mm, matrix 256x192, 160 slices, TI 1100 ms, flip angle 9 degrees, effective voxel resolution of 0.9375 x 0.9375 x 1mm) was acquired to aid spatial normalization to standard atlas space.  The emotion identification task was displayed using Presentation software, and responses and response times were recorded using a custom fiberoptic response pad. To acclimate subjects to the MRI environment, a mock scanning session allowed practicing the task on a decommissioned MRI scanner and head coil accompanied by acoustic recordings of the noise produced by gradient coils for each scanning pulse sequence.  Feedback regarding head movement was provided using the MoTrack motion tracking system, and motion disrupted a movie viewed by the participant.  


_Image Processing_

Data processing was conducted using tools that are included in FSL (Jenkinson et al., 2012), implemented using XCP (Ciric et al., In Preparation). Proprocessing of images included Images were distortion corrected using FUGUE, slice-time corrected, skull-stripped with BET (Smith, 2002), motion-corrected with MCFLIRT (Jenkinson et al., 2002), spatially smoothed with SUSAN at 6mm FWHM (Smith and Brady, 1997), and grand-mean scaled using mean-based intensity normalization. Subject-level statistical analyses were carried out with a canonical hemodynamic response function in FEAT using FILM (Woolrich et al., 2009). Events were modeled as 5.5sec boxcar, matching the duration of face presentation.  Statistical maps were co-registered to the T1 image using boundary-based registration (Greve et al., 2009), and normalized to a study-specific PNC adolescent template using the top-performing deformable registration included in ANTs (Avants et al., 2008; Klein et al., 2010). All transformations were concatenated so only one interpolation was performed.  Images were down-sampled to 2-mm resolution prior to group-level analysis. 

_References_

Avants, B.B., Epstein, C.L., Grossman, M., and Gee, J.C. (2008). Symmetric diffeomorphic image registration with cross-correlation: evaluating automated labeling of elderly and neurodegenerative brain. Med Image Anal 12, 26-41.

Gur, R.E., McGrath, C., Chan, R.M., Schroeder, L., Turner, T., Turetsky, B.I., Kohler, C., Alsop, D., Maldjian, J., Ragland, J.D., and Gur, R.C. (2002). An fMRI study of facial emotion processing in patients with schizophrenia. Am J Psychiatry 159, 1992-1999.

Greve, D.N., and Fischl, B. (2009). Accurate and robust brain image alignment using boundary-based registration. Neuroimage 48, 63-72.

Jenkinson, M., Bannister, P., Brady, M., and Smith, S. (2002). Improved optimization for the robust and accurate linear registration and motion correction of brain images. Neuroimage 17, 825-841.

Jenkinson, M., Beckmann, C.F., Behrens, T.E., Woolrich, M.W., and Smith, S.M. (2012). FSL. Neuroimage 62, 782-790.

Klein, A., Andersson, J., Ardekani, B.A., Ashburner, J., Avants, B., Chiang, M.C., Christensen, G.E., Collins, D.L., Gee, J., Hellier, P., Song, J.H., Jenkinson, M., Lepage, C., Rueckert, D., Thompson, P., Vercauteren, T., Woods, R.P., Mann, J.J., and Parsey, R.V. (2009). Evaluation of 14 nonlinear deformation algorithms applied to human brain MRI registration. Neuroimage 46, 786-802.

Loughead, J., Gur, R.C., Elliott, M., and Gur, R.E. (2008). Neural circuitry for accurate identification of facial emotions. Brain Res 1194, 37-44.

Satterthwaite, T.D., Wolf, D.H., Pinkham, A.E., Ruparel, K., Elliott, M.A., Valdez, J.N., Overton, E., Seubert, J., Gur, R.E., Gur, R.C., and Loughead, J. (2011). Opposing amygdala and ventral striatum connectivity during emotion identification. Brain Cogn 76, 353-363.

Smith, S.M., and Brady, J.M. (1997). SUSAN a new approach to low level image processing. International journal of computer vision 23, 45-78.

Smith, S.M. (2002). Fast robust automated brain extraction. Hum Brain Mapp 17, 143-155.

Wolf, D.H., Satterthwaite, T.D., Calkins, M.E., Ruparel, K., Elliott, M.A., Hopson, R.D., Jackson, C.T., Prabhakaran, K., Bilker, W.B., Hakonarson, H., Gur, R.C., and Gur, R.E. (2015). Functional Neuroimaging Abnormalities in Youth With Psychosis Spectrum Symptoms. JAMA Psychiatry 

Woolrich, M.W., Jbabdi, S., Patenaude, B., Chappell, M., Makni, S., Behrens, T., Beckmann, C., Jenkinson, M., and Smith, S.M. (2009). Bayesian analysis of neuroimaging data in FSL. Neuroimage 45, S173-S186.
