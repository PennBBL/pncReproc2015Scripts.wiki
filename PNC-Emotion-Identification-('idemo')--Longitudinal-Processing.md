##Overview
BOLD imaging data were acquired during the emotion identification task for subjects aged between 8 and 21; this task was based on the Penn Emotion Identification task described [here](http://www.sciencedirect.com/science/article/pii/S0165027009006153). For the original application to imaging data including task design, please cite [this paper](http://www.sciencedirect.com/science/article/pii/S0006899307026534). One prior PNC report has used this data--[Wolf et al.](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4581844/) Following acquisition, all subject data were initially stored in an XNAT repository and subsequently downloaded for processing using the computing cluster of the Centre for Functional Neuroimaging.

The processing output directory for this pipeline is

`/data/joy/BBL/studies/pnc/processedData/idemo/idemo_201610/`
Processing

### Processing
The longitudinal data was processed using the pipeline described here. [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-Emotion-Identification-('idemo')-Task-fMRI-Data-Processing). We arrived to the final longitudinal sample (805 subjects) using the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/checkIdemoRawData.sh). We used the following [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_generateCohortFile_2016Dec15.sh) to generate the cohort file that was passed to the XCP Pipeline. This is the [design file](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/idemo/goReprocessingLongitudinalVals/processing/n2416Idemo_DesignFile_2016dec15.dsn) that was used to process the data. 


