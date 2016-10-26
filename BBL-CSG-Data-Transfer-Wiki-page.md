## Overview

The goal of this page is to document what PNC data is shared as part of BBL-Complex Systems Group collaborations, and provide locations for data to be transferred to CSG drives on CFN, engineering servers, etc.  This page will be updated as new projects evolve and are approved.  Note that all projects using PNC data must first be approved by the PNC PI (Raquel E. Gur), usually through the data access and publications committee (which meets monthly); each project is only approved for the specific data types requested. That being said: if more data would be useful, it is easy to amend the project request.


##Documentation

* Processing for each pipeline is documented in a GitHub wiki, with all code in the associated repo.  

* Check out the full list of wikis [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki). 

* Check out detailed information on applying QA criteria [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data).  Everyone using PNC data should look this over, and follow up with questions, as things often go sideways at this step.

* QA summary codes for each modality is summarized in a dedicated QA file: “n1601_[modality]QA.csv”

##Template
Creation of the study-specific PNC template is detailed in it’s own wiki [here.](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation).  The template and tissue priors can be found in the “template” folder.  JLF segmentation of the template is also in that folder).

##Data location   

All data is located on CFN here. 

/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/

Specific paths to project relevant files are described below.

##Currently approved projects (as of 10/26/2016):

Currently listed projects are listed individually below, including paths to data which can be pulled. Note that this page does NOT presently list joint projects that are led by those who sit at the BBL (Graham, Shi, Cedric, etc), where data will stay in the `/data/joy/BBL/` directory tree on CFN.

#1.  Algebraic-topological signatures of neurodevelopment, and their relationship to controllability, synchronizability, and cognition.
Project lead: Chad Gusti

**Data types for this project:**

1. Demographics:
`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/demographics/demographics.csv`


2. T1 image quality data: see sample selection wiki for more information [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data).

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/n1601_t1QaData.csv`

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/t1struct/t1QADataDictionary.txt`

**NOTE**: at present can use the general T1 QA exclusion.  Post-processing QA of v5.3 parcellations is ongoing and will be updated shortly.  Will keep you in the loop.


3. Resting state data:

a. Resting state QA information

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/rest/n1601_RestQAData.csv`
`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/rest/restQADataDictionary.csv`

b.  Resting state timecourses & networks in laussanne 234 parcellation:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/rest/restNetwork_lausanne234`


4.  Diffusion data:

a. Diffusion QA information: 

/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/dti/n1601_dti_QA_09_27_2016.csv

[data dictionary pending, see associated interim wiki [here](/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging/dti/n1601_dti_QA_09_27_2016.csv)]. Would use the 





