# How Anatomical Images were Processed 

General Overview: Various metrics can be derived from the anatomical T1 mprage image. The metrics of interst include but are not limited to, cortical thickness, region of interest segmentation, and gray matter density. Papers explaining the introduction to these methods can be found below:  

1. [Cortical Thickness](http://noodle.med.yale.edu/papers/tmicortex.pdf) 
2. [ROI volume](http://www.sciencedirect.com/science/article/pii/S1053811906006458)  
3. [Gray Matter Density](https://www.ncbi.nlm.nih.gov/pubmed/9343609)

Each respective pipeline is expanded upon below.

## Cortical Thickness

Brief: Cortical thickness aims to find the respective voxel's distance from the white matter and cerebral spinal fluid's respective boundary for every cortical gray matter voxel.  This goal was performed on the CFN cluster for the PNC data using 
[ANTs'](https://github.com/stnava/ANTs) cortical thickness pipeline. The methods and theory behind the cortical thickness pipeline are detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502). 







Cortical thickness looks to find the respective voxel's distance from the white matter to the csf. The required input for this operation to occur is a raw structural mprage image.  

This task was performed using [ANTs'](https://github.com/stnava/ANTs) cortical thickness pipeline. The pipeline is detailed in [this paper](https://www.ncbi.nlm.nih.gov/pubmed/19150502). The major workhorse behind this pipeline is a bash script which is found within the ANTs release [here](https://github.com/stnava/ANTs/blob/master/Scripts/antsCorticalThickness.sh). The BBL implemented this script and called it using [this](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCT_sge.sh) bash script in order to run this on the PNC sample. 
  
A more detailed breakdown of the ANTsCT pipeline, specific to the BBL's implementation, can be found [here](https://github.com/PennBBL/pncReproc2015Scripts/wiki/ANTs-Cortical-Thickness-(ANTsCT)#pipeline)

Cortical thickness ROI values were produced using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh). It follows logic similar to that of the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod), in that [afni's](https://afni.nimh.nih.gov/afni/) [3dROIstats](https://afni.nimh.nih.gov/pub/dist/doc/program_help/3dROIstats.html) was used to produce the average value within each ROI for the specified mask. GMD values are also produced in this script and will be further expanded upon lower in this wiki. 

## Joint Label Fusion

[Joint label fusion](https://www.ncbi.nlm.nih.gov/pubmed/24319427) is a system to apply a ROI label to a anatomical image using a registration based segmentation method. The required input in order to run JLF following the BBL's steps are a brain extracted image from the output of the [ANTsCT pipeline](https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT).

JLF Also required a specific ANTs build which can be found on chead here:

`/data/joy/BBL/applications/ANTsJLF_201603/`

The hierarchy of scripts required to call ants JLF is as follows 1 being the highest level script which is called:

1. [submitWrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/submitWrapper.sh)  
2. [run_JLF_wrapper.sh](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/run_JLF_wrapper.sh)
3. [antsJLF_OASIS30CustomSubset_afgr.pl](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/jlf/procScripts/antsJLF_OASIS30CustomSubset_afgr.pl)
4. [antsJointLabelFusion.sh](https://github.com/stnava/ANTs/blob/master/Scripts/antsJointLabelFusion.sh)

In order to submit JLF jobs in bulk to [CFN's](https://cfn.upenn.edu/index.htm) sge grid run the submitWrapper script as follows:

`submitWrapper.sh 1`

In order to run one subject specifically run the antsJLF_OASIS30CustomSubset_afgr.pl script as follows:

`antsJLF_OASIS30CustomSubset_afgr.pl <inputBrain.nii.gz> <outputFileRoot> <brainExtractedFlag> <keepWarpsFlag> <atlasSubset>`

The atlas subset used to process the PNC was the Younger24 subset of the [OASIS](http://www.oasis-brains.org/) label set. Here are the demographics of this atlas subset:

  Sex   
  F:16  
  M: 8   

 Age  
 Min.   :18.00  
 1st Qu.:20.00          
 Median :22.50  
 Mean   :24.96  
 3rd Qu.:28.25  
 Max.   :45.00  

The OASIS label set can be found here on chead:

`/data/joy/BBL/labelSets/OASIS30/`

## GMD

GMD values are actually the results from a soft segmentation of a structural image. A soft segmentation is a set of probability for each voxel belonging into a hard label. The sum of a set of probability labels will equal to 1 for each voxel within a masked area. The soft segmentation used to produce the GMD values came from [Atropos](https://www.ncbi.nlm.nih.gov/pubmed/21373993) tool which is part of the [ANTs](https://github.com/stnava/ANTs/) toolkit.

The GMD processing is dependent upon the completion of the ANTsCT pipeline, following the completion of cortical thickness processing GMD and CT values were produced using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh) which closely follows the logic of the [roiquant](https://github.com/PennBBL/restBold/blob/master/modules/roiquant/roiquant.mod). The logic behind the atropos segmentation technique came from [Stathis](http://egenn.github.io/ssnn.html), who was motivated to produce a prior free GMD value. This is performed by initializing the segmentation of the anatomical image's 3 tissue classes with priors from the output of k-means. This allows us to derive GMD values in subject space which allows us to avoid any forms of interpolation, or smoothing, which may alter GMD values. **ADD A LINK TO STATHIS' PAPER WHEN PUBLISHED** 

The [GMD post processing script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/antsCTPostProcAndGMD.sh) was run on chead using [this script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/antsCT/submitWrapper.sh). An example for how to call this script can be found below:

`/bin/bash submitWrapper.sh` 

## Structural Module

A structural xcp module was produced although for the n1601 each of these modalities were produced using the methodology found above. The structural module was written in order to wrap up the goals of the CT, GMD, and JLF specific pipelines. The structural module can be found [here](https://github.com/PennBBL/restBold/blob/master/modules/structural/structural.mod). 