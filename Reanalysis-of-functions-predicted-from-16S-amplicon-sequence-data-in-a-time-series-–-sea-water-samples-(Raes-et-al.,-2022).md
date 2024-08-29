# Background
16S amplicon sequences were analyzed for the year 2014, as part of a weekly time-series, in the Bedford Basin, at a depth of 60m. Potential functions were predicted from 16S Amplicon Sequence Variants (ASVs) using PICRUSt2. Statistical analysis of predicted functions revealed Lipid Biosynthesis as having significant positive correlation with Spring blooms. We used JarrVis to re-analyze some of this data to explore seasonal or monthly changes in the microbial community that contributed to this function.

# Input file preparation
The stratified function files (predicted by PICRUsT2) are available for download from [here](https://figshare.com/account/home#/projects/210250). 

We used the pathway predictions file `path_abun_contrib.tsv.gz` and a file mapping the MetaCyc pathway IDs to the corresponding descriptive names `MetaCyc_Pathways_BB_PICRUSt2_v.2.4.1.csv`.


The stratified file was then converted to an input format for JarrVis using the following script:
```
python scripts/convert_picrust2_to_stratified_output_format.py --PicrustStratContribFilename path_abun_contrib.tsv.gz --Qiime2TaxonomyForASVs BB_timeSeries_qiime2-6Level-taxonomy.txt --outfilename BBTimeSeries_InputForJarrVisComplete.txt --mapMetaCycID2names Y --MetaCycMapfile MetaCyc_Pathways_BB_PICRUSt2_v.2.4.1.csv
``` 

# Results
From this file, we filtered the data to use only the samples for the year 2014 collected at 60m depth and involving the Function **Lipid Biosynthesis** for further analysis. The input file used for JarrVis analysis and the corresponding metadata file can be downloaded [from here](https://figshare.com/account/home#/projects/210250)

The Input file for the 2014 60m samples and the corresponding metadata file were uploaded in the JarrVis app and the resulting plot was interactively modified to sort the samples by month to visualize the monthly changes in the microbes contributing to the **Lipid Biosynthesis** function.

![SankeyPlot-lipidBio-months html-ThioglobusHighlight-edited](https://github.com/dhwanidesai/JarrVis/assets/7442573/4cf35dff-aa56-4a80-9f09-6924109e812e)
