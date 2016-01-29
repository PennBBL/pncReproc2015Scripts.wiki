# How Dico'ed images for PNC ASL, iDemo, frac2back, and restbold were created 

General Overview: Distortion correction is applied to images in order to address issues with areas of the brain near cavity's such as the frontal orbital areas. The proximity to the air creates some issues with the raw images. Applying distortion correction seeks to correct these issues. In order to apply the distortion correction a B0 map must first be created, and then the B0 map will be applied to the modality of choice. 

##1.) Create the B0 Maps**

Script to Use: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/dico_b0calc_v4_afgr.sh

Syntax: dico_b0calc_v4_afgr.sh _outputDirectoryPath_ _RawB0MagnitudeMapDirectory_ _RawB0PhaseMapDirectory_ _rawT1_ _extractedT1_

Example call:



    dico_b0calc_v4_afgr.sh \		
    /data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217 \		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S006/ \		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S007/ \		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/mprage/99991_20111222x6217_t1.nii.gz \		
    /data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/99991/20111222x6217/ExtractedBrain0N4.nii.gz

**(Note that this script requires no flags)

Motivation:This script is used to convert the magnitude and phase images into a distortion map in radians per second which can be used to apply the distortion correction to the images of interest. 


Example Output Directory:
    /data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217

Example Output Contents and explanation of what they are:

    99991_20111222x6217_mag1_brain.nii - ??
    99991_20111222x6217_mag1.nii - ??
    99991_20111222x6217_mag2.nii - ??
    99991_20111222x6217_mask.nii - ??
    99991_20111222x6217_rpsmap.nii - distortion map in radians per seconds 
    99991_20111222x6217_shims.txt - ??
    99991_20111222x6217_sortresult.txt - ??

###Example Images
**mag1_brain.nii example images**

![Coronal Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1Brain/Screen%20Shot%202016-01-29%20at%202.47.00%20PM.png)
![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1Brain/Screen%20Shot%202016-01-29%20at%202.47.04%20PM.png)
![Axial Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1Brain/Screen%20Shot%202016-01-29%20at%202.47.09%20PM.png)


**mag1.nii example images**

![Coronal Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1/Screen%20Shot%202016-01-29%20at%202.36.42%20PM.png)
![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1/Screen%20Shot%202016-01-29%20at%202.36.48%20PM.png)
![Axial Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1/Screen%20Shot%202016-01-29%20at%202.36.52%20PM.png)

**mag2.nii example images**

![Coronal Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag2/Screen%20Shot%202016-01-29%20at%202.50.01%20PM.png)
![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag2/Screen%20Shot%202016-01-29%20at%202.50.03%20PM.png)
![Axial Phase](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/wikiImages/dicoWikiImages/mag2/Screen%20Shot%202016-01-29%20at%202.50.06%20PM.png)

**mask.nii example images**

![Coronal Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mask/Screen%20Shot%202016-01-29%20at%202.50.52%20PM.png)
![Sagital Phase](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/wikiImages/dicoWikiImages/mask/Screen%20Shot%202016-01-29%20at%202.50.54%20PM.png)
![Axial Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mask/Screen%20Shot%202016-01-29%20at%202.50.56%20PM.png)

**rpsmap.nii example image**

![Coronal Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/rpsmap/Screen%20Shot%202016-01-29%20at%202.51.27%20PM.png)
![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/rpsmap/Screen%20Shot%202016-01-29%20at%202.51.30%20PM.png)
![Axial Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/rpsmap/Screen%20Shot%202016-01-29%20at%202.51.33%20PM.png)

##1.1) Job Submission for Create B0 Maps**

The creation of the rps images, which is performed by dico_b0calc_v4_afgr.sh was called from within a for loop. This for loop can be found within /data/joy/BBL/projects/pncReproc2015/dico/runB0Calc.sh




Required inputs for runB0Calc.sh are a csv with the structure of:

bblid,scanid,dateid

Example:

100031,3818,20100918 \
100050,8309,20130810 \
100056,4008,20101023 \
100088,6853,20120514 \
100088,8463,20130830

runB0Calc.sh was called from within a for loop, the call looked like:

    for i in 0{0..9} {10..43} ; do 
      qsub /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/runB0Calc.sh ${i} ; 
    done



**2.) Apply B0 Maps to Functional and Perfusion acquisitions**

Script to Use: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/applyDicoCorrectWrapper.sh

Syntax: applyDicoCorrectWrapper.sh -r _rpsmaps.txt_ -e _sgeerroroutputpath_ -o _sgroutputpath_ -l _scripterroroutput_ 

      -r is a list of rps maps (which is the output from dico_b0calc_v4_afgr.sh) in a text file

Motivation: This script will apply the distortion correction to all of the functional and perfusion images stored in the pnc directory.

Example Call: /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/applyDicoCorrectWrapper.sh -r /home/arosen/dicoFunctionTesting/data/allB0MapList.txt

The output of head /home/arosen/dicoFunctionTesting/data/allB0MapList.txt looks like:
/data/joy/BBL/studies/pnc/processedData/b0map/104078/20110408x4808/104078_20110408x4808_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/100031/20100918x3818/100031_20100918x3818_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/103572/20101105x4067/103572_20101105x4067_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/103572/20120913x7229/103572_20120913x7229_rpsmap.nii
/data/joy/BBL/studies/pnc/processedData/b0map/102886/20110507x4983/102886_20110507x4983_rpsmap.nii


Notes: Each sequence is given a dico directory, within the dico output for the specified subject a *_dico.nii image will be created - this is the corresponding sequences distortion corrected images. This script will only work for the pnc data structure at the moment. 

For sequenceid: idemo 
    bblid: 99991
    scanid: 6217
    dateid: 20111222 

A directory is created in /data/joy/BBL/studies/pnc/processedData/idemo/dico

The created directory is /data/joy/BBL/studies/pnc/processedData/idemo/dico/99991/20111222x6217

The contents of the directory are:
99991_20111222x6217_dico.nii - output distortion corrected image  
 
99991_20111222x6217_shims.txt - ??

99991_20111222x6217_shiftmap.nii - ??


