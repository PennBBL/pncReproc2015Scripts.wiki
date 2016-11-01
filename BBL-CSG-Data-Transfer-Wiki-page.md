## Overview

The goal of this page is to document what PNC data is shared as part of BBL-Complex Systems Group collaborations, and provide locations for data to be transferred to CSG drives on CFN, engineering servers, etc.  This page will be updated as new projects evolve and are approved.  Note that all projects using PNC data must first be approved by the PNC PI (Raquel E. Gur), usually through the data access and publications committee (which meets monthly); each project is only approved for the specific data types requested. That being said: if more data would be useful, it is easy to amend the project request.


##Documentation

* Processing for each pipeline is documented in a GitHub wiki, with all code in the associated repo.  

* Check out the full list of wikis [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki). 

* For each modality, there is both a _processing_ wiki and a _QA_ wiki.  Boilerplate methods text are provided as well.

* Check out detailed information on applying QA criteria [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data).  Everyone using PNC data should look this over, and follow up with questions, as things often go sideways at this step.

* QA summary codes for each modality is summarized in a dedicated QA file: “n1601_[modality]QA.csv”



##Brief orientation to relevant data

Below are detailed where to find the files that are necessary for most every project.


###Demographics

Can be found here, along with the associated data dictionary:
`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/demographics/`


###Template
Creation of the study-specific PNC template is detailed in it’s own wiki [here.](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation).  With the custom template, there are tissue priors, and multiple common parcellation schemes which have been moved into that space (including JLF/OASIS, Power, Gordon, Glasser).  

The template can be found here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/pncTemplate`


###Cognitive data

Nearly all projects have include this data.  

All cognitive data is here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/cnb`

Note that this file (`n1601_cnb_domainScores_factorscores.csv`) includes both domain scores for specific cognitive tests as well as factor scores derived by Tyler Moore. Factor scores are described in [this paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4345134/)




###T1 image quality data

See sample selection wiki for more information [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data).

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/n1601_t1QaData.csv`

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/t1QADataDictionary.txt`

**NOTE**:  Post-processing QA of FS v5.3 parcellations is ongoing and will be updated shortly.  Will keep you in the loop. At present would use the general t1Exclude criteria.


###Resting state functional connectivity networks

Resting state data is available in multiple networks, including JLF/OASIS, Gordon, Power, Glasser, and Lausanne234.  For each node system, both timeseries and pearson correlation based networks are present.  See the resting state wikis for extensive details on processing and QA procedures.  Furthermore, note that ALFF and ReHo are available for Glasser and JLF parcellations as well.  All data can be found here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/rest`

For further details, please consult the resting connectivity [processing wiki](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-resting-BOLD) and the resting connectivity [QA wiki](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-resting-BOLD:-sample-selection-for-n=1,601-cross-sectional-data-freeze).


###N-back: in-scanner behavioral data, activation data, and networks

The data from the fractal n-back task is available in multiple forms, including a) activation values from a GLM both as voxelwise maps and parcel-wise summaries; b) timeseries data from the glasser parcels both with and without task regression; and c) in-scanner behavioral data.   

All n-back data can be found here: 

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/nback`

For further details, please consult the [processing](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-fractal-nback-BOLD) and [QA](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-fractal-nback-BOLD:-sample-selection-for-n=1,601-cross-sectional-data-freeze) wikis:

Note that for the n-back would apply the last level of inclusion/exclusion criteria based on in-scanner behavioral QA, as detailed in the sample assembly wiki [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data) (i.e., `nbackZerobackNrExclude`).

Also, note that for most studies looking for behavioral associations with WM performance in this data, we reccommend using the signal detection measure dPrime across all levels of the task.   This is coded as `nbackBehAllDprime` in this file:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/nback/n1601_nbackBehavior_from_20160207_dataRelease.csv`

###Diffusion tractography networks

Documentation for these are still forthcoming.  Also, expect substantial re-processing of this data moving forward as we develop more integrated pipelines.  However, at present there are multiple edge measures available for the lausanne234 scale, including probabilistic streamlines, deterministic streamlines, and deterministic FA-weighted networks.  Graham Baum produced these, and will be adding to the documentation.  Note that additional scales and edge measures are also available and will be updated.   Diffusion networks and a QA file is here:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/dti/`

In the QA file, would use the `64_exclude` column as the data quality exclusion.  

While no specific tractography wiki is yet present, there is a diffusion processing wiki in progress [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-resting-BOLD:-sample-selection-for-n=1,601-cross-sectional-data-freeze), and some details on the QA file [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-DTI-QA-requirements).
 

##Currently approved projects (as of 10/26/2016):

Currently listed projects are listed individually below, including paths to data which can be pulled. Note that this page does NOT presently list joint projects that are led by those who sit at the BBL (Graham, Shi, Cedric, etc), where data will stay in the `/data/joy/BBL/` directory tree on CFN.


###1.  Algebraic-topological signatures of neurodevelopment, and their relationship to controllability, synchronizability, and cognition.

Project lead: Chad Gusti

Faculty lead: Dani Bassett

**Data types for this project:** demographics, cognitive data, resting networks, diffusion networks
**Suggested subject-level exclusion criteria:** "low threshold normal"


###2.  Novel methods of network annotation reveal sub-networks which support executive function

Project lead: Andrew Murphy

Faculty leads: Ted Satterthwaite & Dani Bassett

**Data types for this project:** demographics, cognitive data, n-back networks, n-back activation data, n-back in-scanner behavioral performance
**Suggested subject-level exclusion criteria:** "low threshold normal"



