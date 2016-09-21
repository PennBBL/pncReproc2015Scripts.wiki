##Materials and methods
###Task-free data from the Philadelphia Neurodevelopmental Cohort

##Overview

Task-free data were acquired for a total 1397 subjects aged between 8 and 21 (Satterthwaite et al., 2014, 2016). Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

##Acquisition

Task-free data were acquired on a Siemens Tim Trio 3T scanner with a 32-channel head receive coil. For each subject, approximately 6 minutes of functional data were acquired as BOLD-weighted timeseries (124 volumes; T<sub>R</sub> = 3000ms; T<sub>E</sub> = 32ms; FoV = 192 × 192mm; resolution 3mm isotropic). During the scan epoch, subjects were instructed to keep their eyes open and fixate on a white crosshair against a dark background. Prior to the scan session, a mock scanning session was conducted to acclimate subjects to the scan environment.

##Processing

Task-free data were processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an XCP design file (.dsn).

####Distortion correction

During echoplanar image acquisition, the magnetic field introduces artefactual distortions into the acquired image, resulting in artefactual compaction or expansion (warping) of certain image regions. These distortions can be problematic; for instance, they may reduce the quality of image registration. Using information in B0-weighted fieldmaps (acquired concurrently with the echoplanar sequence), it is possible to correct for these field-induced distortions and "unwarp" the acquired image. Preparation of fieldmaps is described [elsewhere](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps).

The XCP Engine's distortion-correction (`dico`) module is currently designed for internal (BBL) use only. It deploys an internal [BBL-only script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh), which itself enwraps FSL's [FUGUE](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE) utility. During the distortion correction procedure, an approximation of the temporal signal-to-noise ratio (tSNR) was computed using [3dTstat](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dTstat.html) as the ratio of mean voxelwise intensity over time ("signal") to the standard deviation of (detrended) voxelwise intensity over time ("noise").

####Preprocessing

Standard fMRI pre-processing steps were completed using the XCP Engine's `prestats` module. First, to allow time for equilibration of the magnetic field, the initial 4 volumes of the task-free scan were discarded and omitted from further processing, resulting in a 120-volume timeseries. Estimates of framewise and overall subject motion were obtained using [MCFLIRT](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/MCFLIRT) (Jenkinson et al., 2002) to realign all functional volumes to a selected reference. Brain voxels were identified and extracted using <span style="font-variant: small-caps">[BET]</span>(http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/BET) (Jenkinson et al., 2005). Data were subsequently demeaned, and linear and quadratic trends were removed using a linear fit.

####Coregistration

In order to enable ROI-based analyses and voxelwise standardisation across subjects, each subject's echoplanar image was registered first to the same subject's structural image and afterward to a common template space. The J.E.B.B.U.S.H. protocol was deployed to this end. This procedure entailed two sets of transforms: (1) a map between echoplanar and structural space, and (2) a map between structural and template space. The preparation of map (2) was handled 

####Denoising/confound regression

####Regional homogeneity quantification

####Amplitude of low-frequency fluctuations quantification

####Network analysis

####Normalisation

##Image quality assessment

####Subject movement

####Voxelwise coverage

####CSV assembly

##BibTeX