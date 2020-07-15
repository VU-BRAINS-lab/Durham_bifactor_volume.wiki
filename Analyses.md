### Primary regional GMV analyses (Tables S1 and S2)

In Mplus, use the following scripts: 

* Use [LD_BifactorVol_Desikan_ROIs.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_ROIs.inp) to run the ROI analyses for the 68 cortical regions
* Use [LD_BifactorVol_Subcortical_ROIs.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_ROIs.inp) to run the ROI analyses for the 19 subcortical regions

The two scripts above analyze associations between regional gray matter volumes (GMV) and the psychopathology factors from the bifactor model (general psychopathology, specific conduct problems, specific internalizing, and specific ADHD) controlling for the primary covariates (age, sex, race/ethnicity, MRI model). Details below.

* Load the subject data from the .dat file 
* Specifies variable names in the .dat file in the correct order 
* Specifies which variables will be used in the analyses
* Specifies which variables are categorical 
* Specifies notation for missing variables
* Applies post-stratification weights to account for the stratification of the sample in data collection sites
* Specifies ID variable
* Accounts for clustering within families
* Standardizes the brain volume variables
* Specifies the analysis estimator, iterations, and type
* Runs a confirmatory bifactor model with the CBCL items
* Runs SEM models for each brain volume according to the following formula: regional GMV = age + sex + race/ethnicity + MRI model + general psychopathology + internalizing + ADHD + conduct problems 

### Sensitivity regional GMV analyses (Tables S3 and S4)

In Mplus, use the following scripts: 
* Use [LD_BifactorVol_Desikan_ICVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_ICVSensitivity.inp) to run the intracranial volume (ICV) sensitivity analyses for the cortical regions
* Use [LD_BifactorVol_Desikan_GMVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_GMVSensitivity.inp) to run the total GMV sensitivity analyses for the cortical regions
* Use [LD_BifactorVol_Desikan_IncomeParentalEduSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_IncomeParentalEduSensitivity.inp) to run the income and parental education sensitivity analyses for the cortical regions
* Use [LD_BifactorVol_Subcortical_ICVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_ICVSensitivity.inp) to run the ICV sensitivity analyses for the subcortical regions 
* Use [LD_BifactorVol_Subcortical_GMVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_GMVSensitivity.inp) to run the total GMV sensitivity analyses for the subcortical regions
* Use [LD_BifactorVol_Subcortical_IncomeParentalEduSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_IncomeParentalEduSensitivity.inp) to run the income and parental education sensitivity analyses for the subcortical regions 

All of the scripts above analyze associations between regional GMVs and the psychopathology factors from the bifactor model (general psychopathology, specific conduct problems, specific internalizing, and specific ADHD) controlling for the primary covariates (age, sex, race/ethnicity, MRI model), just as the primary scripts above. However, these scripts also control for the corresponding additional sensitivity covariates (ICV, total GMV, income and parental education). 

### Data extraction (Tables S1, S2, S3, S4, S5, and S6)

In R, use this script: [LD_BifactorVol_ExtractingMplusResults.R](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_ExtractingMplusResults.R) to extract data from the Mplus output files and perform FDR correction on the p-values. This script will create a .csv file with the factor name, standardized beta estimate, standard error of estimate, z-score, raw p-value, and FDR corrected p-value for each brain region that was included in the corresponding Mplus script and in the same order as analyzed in the script. 

* Read Mplus output file (specify file name)
* Read standardized results 
* Read the index of regression results for each factor
* Read the p-value of regression results
* Perform FDR correction
* Covert corrected p-values to data frame and round to 3 decimal places
* Create data frames to store data for each factor
* Write data to .csv file (can specify file name accordingly)

### Demographics (Table 1)

In R, use this script: [LD_BifactorVol_Demographics.R](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Demographics.R) to obtain the demographics for the final sample included in the primary analyses (N = 9,608). 

* Load data from the .dat file and append column names
* Find mean and SD of sample age 
* Find number and percentage of each sex
* Find number and percentage of each race/ethnicity category 
* Find number and percentage of each income category
* Find number and percentage of each parental education category

### Scatterplots (Figures 2, 3, and 4)

In Mplus, use this script: [LD_BifactorVol_BifactorScores.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_BifactorScores.inp) to extract factor scores for each psychopathology factor for each participant to use for scatterplots. 

* Replicate the prior Mplus scripts, but run the bifactor model only without any brain volume regressions included
* Add these lines at the end of the Mplus script in order to export the factor scores in a .dat file

   `savedata: FILE IS Bifactor.dat; SAVE=FSCORES;` 

In R, use this script [LD_BifactorVol_CorticalScatterPlots.R](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_CorticalScatterPlots.R) to create scatterplots plotting the total cortical GMV and bifactor scores for each factor. 

* Load data from the .dat file with the extracted factor scores and add column names (names of variables in the .dat file are listed in the Mplus output file in order)
* Delete all data from that .dat file but for the subject IDs and the factor scores
* Load the original dat file with all data in it
* Merge the two dat files
* Create a vector with all 68 cortical regions
* Create a sum variable for all 68 cortical regions for each participant and convert from cubic mm to cubic cm
* Create grouped variables for MRI model and race covariates
* Define the covariates as factors (sex, race/ethnicity, MRI model) or as numeric (psychopathology factors, age)
* Run model
* Convert the fitted object to the gamViz class to use the tools in mgcViz
* Create scatterplots for each factor separately with specific formatting and save as png files

### Brain Figures (Figures 2, 3, and 4)

* See Brain Figures [here](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/wiki/Brain-Figures)