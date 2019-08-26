Welcome to the pyJUSBB wiki!

After running "python Functional_profiling_class_wise_GUI.py", you see the following window:
![](https://github.com/shahrzadkh/pyJUSBB/blob/master/Figures_for_wiki/GUI_empty_window.png)



# Important notes: 
* This version is supposed works both for single as well as multi-site data. 
* Main_Sample_info_table_CSV_full_path: This is the path to a csv file that has subjects' Ids, and sex, age information, in addition to other columns containing values for all the other confounders and the behavioural measures of interest.
# Optional arguments: 
* Leave the "Base_Sample_name" empty. This will then read files in BIDS format. 
* Diagnosis exclusion criteria: 
`The exclusion is either 'loose' or 'strict',referring to name of the column In the Main_Sample_info_table.  Do not choose it if you do not have such column in your table. 
* Other_important_variable: refers to the name of a column in the "Main_Sample_info_table", which defines the variable that needs to be available for all participants under study. Examples of such variable can be a column of QC, where all participants with acceptable MR-images are coded as "1" and the row is empty for the participants that need to be excluded. leave it empty if you do not have such variable. 
*SITE: This is name of the SITE column. This should be left empty for single site study, or if you do not wish to create dummy variables of the site. 
# Required variables:
* base_analysis_directory: where you want to save your analysis. 
* analysis_directory_name: what you want to name the analysis subdirectory. 
* Confounders_txt_file: This is the path to the text-file that lists names of all confounding variables.
These variables are then selected from the table and the associations are always corrected for these variables. _each line is a separate variable name_
* subsampling_scripts_base_dir: this is a temporary field, referring to the location of the "Mod_01_binning_shahrzad.py". 
* gender and age column names: Here it explicitly asks for the name of the columns, from your table, referring to gender and age of participants. This is needed, as the program "Mod_01_binning_shahrzad.py" tries to generate splits of your data that are age and sex matched. (also it matches participants for SITE, if you have already given a site column name, in the optional variables). 
* ROI_full_path: Path to a text file that contains in each line full path of the ROI, for which behavioral profiling is desired. 
* what_to_extract: How to summarise gray matter volume of each ROI. mean or median, _**choose only one option**_.
* num_parallel_jobs: how many jobs (ROIs) do you want to run in parallel. 
* Image_top_DIR: this is the main imaging directory, which contains for each participant a folder with preprocessed T1-weighted MRI. The preprocessing should be done using CAT12.5.
*Smoothing kernel FWHM: the smoothing kernel size. It is usually selected as 5, 6, 8 or even 0. for 8mm, files should be named as: s8m0wp1 pr s8mwp1 (depending on the modulation option). for 0mm, m0wp1 or mwp1. 
* Modulation Method: _**choose one option**_.
* Cog_list_for_profiling: This is the path to a text file, with names of the cognitive tests and behavioural measures from the "Main_Sample_info_table". 
_**each line is a separate variable name**_
* correlation_method: the choice is either: 'pearson' or 'spearman' or 'sPartial' (i.e. spearman partial) or 'linear_regression'. 
_**Recommended: 'spearman' or 'sPartial'**_
* alpha: the alpha value for generation of confidence interval (CI): CI = 100*(1 -alpha*2)
_**Recommended: 0.05**_
* n_boot: number of bootstrap samples to generate the CI. 
* OUTPUT_type: Figure Or csv
* percent_top_corr: How many top correlating behavioural scores shall be presented in the results. 
_**eg.: 25**_