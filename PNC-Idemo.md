##Materials and methods
###Fractal n-back BOLD imaging data from the Philadelphia Neurodevelopmental Cohort

##Overview
Fractal n-back BOLD imaging data were acquired for subjects aged between 8 and 21 ([Wolf et al., 2016](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4581844/). Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The processing output directory for this pipeline is

`/data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/`

##Acquisition
Acquisition is described on this paper: [(Satterthwaite et al., 2014)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3947233/)

##Processing
Emotional Identification task data was processed using the XCP Engine, a multi-modal toolkit for processing of neuroimages that deploys processing instruments from frequently used software libraries, including FSL, ANTs, and AFNI. The processing design specifications are freely and publicly available online as an [XCP design file (.dsn)](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/task/nback/nback_201607.dsn).

The idemo processing pipeline was executed using the following XCP command:
`xcpEngine -d /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/task/nback/nback_201607.dsn -m c`
