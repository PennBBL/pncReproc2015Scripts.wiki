##Materials and methods
###Task-free data from the Philadelphia Neurodevelopmental Cohort

##Overview

Task-free data were acquired for a total 1397 subjects aged between 8 and 21 (Satterthwaite 2014, 2016). Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

##Acquisition

Task-free data were acquired on a Siemens Tim Trio 3T scanner with a 32-channel head receive coil. For each subject, approximately 6 minutes of functional data were acquired as BOLD-weighted timeseries (124 volumes; T<sub>R</sub> = 3000ms; T<sub>E</sub> = 32ms; FoV = 192 × 192mm; resolution 3mm isotropic). During the scan epoch, subjects were instructed to keep their eyes open and fixate on a white crosshair against a dark background. Prior to the scan session, a mock scanning session was conducted to acclimate subjects to the scan environment.

##Processing

Task-free data were processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an XCP design file (.dsn).

####Distortion correction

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