# Mprage and Mprage Processed Image's QA Process

General Overview: T1 images were re-QA'ed in order to ensure that the processed T1 images were of a quality which would allow for accurate quantification of:

[Cortical Thickness] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) values     
[Cortial Thickness Segmentation] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) values  
[JLF Segmentation] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/jlf/procScripts) values  
[Gray Matter Density] (Link to Come) values  

Of course also to ensure that the brain extraction which is a sub routine of the [Cortical Thickness] (https://github.com/PennBBL/pncReproc2015Scripts/tree/master/antsCT) pipeline was performed accurately. Another motivation was to also ensure that the images would be able to be accurately co registered to within the [xcpEngine](https://github.com/PennBBL/restBold). 

To perform this several steps were taken, the first and foremost important were 3 manual raters from within the BBL went through and rated each individual 1601 mprage on a 3 point scale, this will be further explored in AFGR's T1QA paper to be...(AFGR will add a link to said paper when available). 

Following steps include flagging outliers from the various pipelines 