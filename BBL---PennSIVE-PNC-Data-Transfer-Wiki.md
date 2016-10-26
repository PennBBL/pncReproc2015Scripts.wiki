## Overview

The goal of this page is to document what PNC data is shared as part of BBL-PennSIVE collaborations, and provide locations for data to be transferred to CCEB servers.  This page will be updated as new projects evolve and are approved.  Note that all projects using PNC data must first be approved by the PNC PI (Raquel E. Gur), usually through the data access and publications committee (which meets monthly).

##Approved projects covered in this data transfer
1.	Vanderkar/Shou/Detere Brain/Body
2.	Fontin heteroskedasticity
3.	Linn coupling
4.	Vandekar type I error
BBL faculty contact: Satterthwaite

##Data elements covered by currently approved projects

1) **Demographics**

2) **Inclusion, exclusion, and QA information.**

3) **Voxelwise and regional summary measures for the following modalities**: 

a) Brain structure: T1 weigthed images including thickness, density, volume

b) Brain perfusion: ASL CBF images 

c) Resting state measures including  amplitude of low frequency fluctuation (ALFF), resting regional homogeneity (ReHO)

d) Diffusion images: scalar FA and MD values 

e) N-back activation

## Regional summary measures:

For all modalities, regional data is for two parcellations:

a) Multi-atlas labeling using ANTS joint label fusion and the OASIS atlases (documented [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/PNC-T1-Image-segmentation-with-multi-atlas-labeling)).  This is labeled in the file system as`n1601_jlf[measure].csv`

b) Glasser et al. (nature 2016) functional parcels. Labeled in the file system as `n1601_glasser[measure].csv`

At present would recommend the JLF labels as we don’t have much experience with the Glasser parcels; Glasser parcels may be pending for certain pipelines at present.

Note that regional data should use the `[modality]VoxelwiseExclude` in the QA file.


## Voxelwise data

Voxelwise maps are in PNC-specific template space at 2mm isotropic resolution. Each modality has a unique voxelwise mask.  Each modality also has a specific quality code `[modality]VoxelwiseExclude` in the QA file which provide an index of which participants have adequate coverage in that mask.

##Processing and QA of each modality
* Processing for each pipeline is documented in a GitHub wiki, with all code in the associated repo.  

* QA for each modality at the n=1601 cross-sectional data freeze is documented in a separate, companion wiki

* Check out the full list of wikis [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki). 

* QA summary codes for each modality is summarized in a dedicated QA file: “n1601_[modality]QA.csv”

* Check out detailed information on applying QA criteria [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/How-to-construct-a-sample-using-n=1,601-PNC-data).

##Template: 
Creation of the study-specific PNC template is detailed in it’s own wiki [here.](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation).  The template and tissue priors can be found in the “template” folder.  JLF segmentation of the template is also in that folder).

##Data location   

All data is located on CFN here. 

/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/

Key things to transfer: 

Demographics:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/demographics/demographics.csv`

Subject level inclusion criteria (inc LTN code):

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/health/healthexclude_ltn.csv`

Voxelwise and regional imaging measures, including relevant masks:

`/data/joy/BBL/studies/pnc/n1601_dataFreeze2016/neuroimaging`

