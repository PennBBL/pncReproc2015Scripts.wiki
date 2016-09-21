##Materials and methods
###Task-free data from the Philadelphia Neurodevelopmental Cohort

##Overview

Task-free data were acquired for a total 1397 subjects aged between 8 and 21 (Satterthwaite 2014, 2016). Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

##Acquisition

Task-free data were acquired on a Siemens Tim Trio 3T scanner with a 32-channel head receive coil. For each subject, approximately 6 minutes of functional data were acquired as BOLD-weighted timeseries (124 volumes; T<sub>R</sub> = 3000ms; T<sub>E</sub> = 32ms; FoV = 192 × 192mm; resolution 3mm isotropic). During the scan epoch, subjects were instructed to keep their eyes open and fixate on a white crosshair against a dark background. Prior to the scan session, a mock scanning session was conducted to acclimate subjects to the scan environment.

##Processing

Task-free data were processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an XCP design file (.dsn).

####Distortion correction

During echoplanar image acquisition, the magnetic field introduces artefactual distortions into the acquired image, resulting in artefactual compaction or expansion (warping) of certain image regions. These distortions can be problematic; for instance, they may reduce the quality of image registration. Using information in B0-weighted fieldmaps (acquired concurrently with the echoplanar sequence), it is possible to correct for these field-induced distortions and "unwarp" the acquired image. Pre-processing of fieldmaps is described [elsewhere](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Dico#1-create-the-b0-maps).

The XCP Engine's distortion-correction module is currently designed for internal (BBL) use only. It deploys an internal [BBL-only script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/dico/dico_correct_v2.sh), which itself enwraps FSL's [FUGUE](http://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE) utility. During the distortion correction procedure, an approximation of the temporal signal-to-noise ratio (tSNR) was computed in AFNI as the ratio of mean voxelwise intensity over time ("signal") divided by the standard deviation of (detrended) voxelwise intensity over time ("noise").

####Preprocessing

####Coregistration

####Denoising/confound regression

####Regional homogeneity quantification

####Amplitude of low-frequency fluctuations quantification

####Network analysis

####Normalisation

##Image quality assessment

####Subject movement

####Voxelwise coverage

####CSV assembly

##References