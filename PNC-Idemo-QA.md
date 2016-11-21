###QA Process

We flagged 58 subjects based on five categories:

1. They were excluded due to being outliers in spatial correlation between template inn subject space and extracted brain image as defined by 2.5 SD below the mean (50 subjects)
2. They were excluded due to being outliers in mean GM over GM CT as 2.5 SD away from the mean (10 subjects)

This is the [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 

This is the path to the output QA: `/data/joy/BBL/projects/pncReproc2015/ravens/N1601_Ravens_QA.csv`

As an additional post-processing step. We inspected the 10 images flagged using the mean GM measure and the 3 images with a spatial correlation lower than 0.95. While there were some extracted brains that were bad, there were all flagged under the T1QA pipeline. 

The post-processing code is located in this [script](https://github.com/PennBBL/pncReproc2015Scripts/blob/master/ravens/n1601_GenerateQA_Ravens_meanCT.R) used to do this. 
