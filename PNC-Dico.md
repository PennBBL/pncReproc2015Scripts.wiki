# How Dico'ed images for PNC ASL, iDemo, frac2back, and restbold were created 

General Overview: Distortion correction is applied to images in order to address distortion in areas of the brain near cavities such as the frontal orbital areas. The proximity to the air introduces distortions to the raw images. Applying distortion correction seeks to remove these artefacts. In order to apply the distortion correction a B0 map must first be created, and then the B0 map will be applied to the modality of choice. 

##1.) Create the B0 Maps

To Execute Creation of B0 Maps for all PNC subjects:

    for i in 0{0..9} {10..87} ; do 
      qsub /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/runB0Calc.sh ${i} ; 
    done

Explanation of execution: the script _runB0Calc.sh_ is a job submission wrapper for dico_b0calc_v4_afgr.sh which is expanded upon in section 1.1, runB0Calc.sh requires a two digit input which points the script to a csv file with a list of BBLID's, SCANID's, and Date of Scans. an example of what one of these csv's contains can be found below. Each of these rows points to a subject in the current chead document storage structure. Each csv contains 25 subject specific rows, there are 88 csv's in total, these csv's can be found in /home/arosen/tempCohortListSplit. The total number of PNC subjects on chead currently is 2184, thus 88 csv's. 

Example:

    100031,3818,20100918  
    100050,8309,20130810  
    100056,4008,20101023   
    100088,6853,20120514   
    100088,8463,20130830  

Script Brief:

_runB0Calc.sh_ does several tasks performs several tasks in preparation for the _dico_b0calc_v4_afgr.sh_ script in order these are 

  1.) convert the raw T1 to RPI orientation - this is performed with melliots forceRPI.sh script, to ensure that both the extracted and raw image are in the correct orientation  
  2.) Create the output directory, every subject regardless of if the magnitude and phase images were acquired had a output directory created for them, output directories will be created in /data/joy/BBL/studies/pnc/processedData/b0map
  3.) Check for the magnitude and phase dicoms that exist for the PNC subject in /data/joy/BBL/studies/pnc/rawData/ 

After these are completed _runB0Calc.sh_ then calls _dico_b0calc_v4_afgr.sh_ which creates the output B0 maps.

**This Job submission script will only work with PNC data**




### 1.1) dicoB0calc_v4_afgr.sh ###

To execute the creation of a individual subjects B0 maps:

    dico_b0calc_v4_afgr.sh  		
    /data/joy/BBL/studies/pnc/processedData/b0map/99991/20111222x6217  	
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S006/  		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/B0MAP_S007/  		
    /data/joy/BBL/studies/pnc/rawData/99991/20111222x6217/mprage/99991_20111222x6217_t1.nii.gz  		
    /data/joy/BBL/studies/pnc/processedData/structural/antsCorticalThickness/99991/20111222x6217/ExtractedBrain0N4.nii.gz

**(Note that this script requires no flags)

Explanation of Execution: dico_b0calc_v4_afgr.sh is a script which creates the output rps maps for each subject, a rps map is a distortion map in radians per seconds. dico_b0calc_v4_afgr.sh requires 5 inputs to run correctly, in order these are
  
  1.) Output directory  
  2.) Dicom directory for either magnitude or phase*  
  3.) Dicom directory for either magnitude or phase*  
  4.) The raw T1 image in RPI orientation  
  5.) The extracted T1 image  

  The script will then produce the images seen below in the listed output directory:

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

####Example Images
**mag1_brain.nii example images**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1Brain/Screen%20Shot%202016-01-29%20at%202.47.04%20PM.png)



**mag1.nii example images**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag1/Screen%20Shot%202016-01-29%20at%202.36.48%20PM.png)


**mag2.nii example images**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/mag2/Screen%20Shot%202016-01-29%20at%202.50.03%20PM.png)

**mask.nii example images**

![Sagital Phase](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/wikiImages/dicoWikiImages/mask/Screen%20Shot%202016-01-29%20at%202.50.54%20PM.png)

**rpsmap.nii example image**

![Sagital Phase](https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/rpsmap/Screen%20Shot%202016-01-29%20at%202.51.30%20PM.png)

**Notes about dico_b0calc_v4_afgr.sh creation**

A new version of dico_b0calc_v3.sh was created because of issues with melliot's V3 variable reading issues. AFGR presumes  this is because of some getopt differences with the bash version on chead. To work around this is, afgr created a new version of dico_b0calc which did not require any input flags, this means that both the inputs are hard coded, as well as the execution options. The hard coded options that afgr changed can be found below.
    
    EXECDIR="/data/joy/BBL/applications/scripts/bin/"  
    dcmfiles=( `ls ${1}/*.dcm ${2}/*.dcm` )  
    ndcm=${#dcmfiles[@]}  
    t1whole=${3}  
    t1brain=${4}  
    do_skullstrip=1  	
    do_demean=1              
    do_despike=1         
    force_RPI=1  
    do_filesort=1   


## 2.) Apply B0 Maps to Functional and Perfusion acquisitions ##

To Apply B0 Maps to PNC Images:

    applyDicoCorrectWrapper.sh -r rpsmaps.txt -e /sge/erroroutputpath/ -o /sgeoutputpath/ -l /script/erroroutput/ 

      
Explanation of Execution: _applyDicoCorrectWrapper_ is a script which will take the rps maps, from the output of _dico_b0calc_v4_afgr.sh_ and apply the distortion correction to the ASL and functional images based on the rps map image. This script is very specific and **will only work for pnc images and requires a very strict directory structure**. 

The call that created all of dico'ed images for all of the pnc images can be seen below:

    applyDicoCorrectWrapper.sh -r /home/arosen/dicoFunctionTesting/data/allB0MapList.txt -l /home/arosen/dicoFunctionTesting/reports/

The -r is the only required input for this script to operate, the corresponding input is a .txt file with the full path of the rpsmap images, an example of what some of these look like in the text file can be found below.

    /data/joy/BBL/studies/pnc/processedData/b0map/104078/20110408x4808/104078_20110408x4808_rpsmap.nii  
    /data/joy/BBL/studies/pnc/processedData/b0map/100031/20100918x3818/100031_20100918x3818_rpsmap.nii  
    /data/joy/BBL/studies/pnc/processedData/b0map/103572/20101105x4067/103572_20101105x4067_rpsmap.nii  
    /data/joy/BBL/studies/pnc/processedData/b0map/103572/20120913x7229/103572_20120913x7229_rpsmap.nii  
    /data/joy/BBL/studies/pnc/processedData/b0map/102886/20110507x4983/102886_20110507x4983_rpsmap.nii  

The script will take the raw 4d image for each of the following sequences, ASL, iDemo, frac2back, and restbold, and apply the correction. Below are examples of what one time point of the raw series looks like.

#### Example Difference Between Raw And Dico'ed Images for frac2back


**frac2back Image**
![Dico and Non-DIco'ed Images] (https://raw.githubusercontent.com/PennBBL/pncReproc2015Scripts/master/wikiImages/dicoWikiImages/dicoExampleDiff/output_so4Mxw.gif)





Each sequence is given it's own dico output directory, an example for how to iDemo images are stored and the output of the script can be found below.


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

Script Brief: This script is essentially a wrapper for /data/joy/BBL/applications/scripts/bin/dico_correct_v2.sh. The script essentially checks for raw file existence, and if the file is found it will then submit a qsub command for dico_correct_v2.sh with all of the required inputs. Required inputs include:  
1.) An Example dicom: A example dicom is required for each scan series type: ASL, iDemo, frac2back, and restbold all have example dicoms which can be found @ /data/joy/BBL/projects/pncReproc2015/exampleDicoms.  
2.)The mag image, this is another output from the _dico_b0calc_v4_afgr.sh_ script, the output is the image with the mag1.nii suffix.  
3.) The output directory  
4.) The rps image, from the output of _dico_b0calc_v4_afgr.sh_  
5.) The rps mask image from the output of _dico_b0calc_v4_afgr.sh_  
6.) The raw nifti 4d image input  
 
##3.) Auditing the output of steps 1 and 2

To Audit B0 Output:

    /data/joy/BBL/projects/pncReproc2015/pncReproc2015Scripts/dico/dicoCorrectWrapperAudit.sh  

Execution Explanation: This script is used to check for the existence of raw and output files, if the raw files exists and the output files. It will check for the raw, as well as any output if raw exists but no output does then it will return an error status flag. The error status flag exists in the form of a number which can be found on the output csv. The csv is written the the user who executes the scripts home directory. The error codes can be found below:  
1 = B0 dicom directories exist but no rps map image exists.  
2 = Error with rest bold dico creation  
3 = Error with PCASL dico creation  
4 = Error with iDemo dico creation  
5 = Error with frac2back dico creation  
 