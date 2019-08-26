Welcome to the pyJUSBB wiki!

After running "python Functional_profiling_class_wise_GUI.py", you see the following window:
![](https://github.com/shahrzadkh/pyJUSBB/blob/master/Figures_for_wiki/GUI_empty_window.png)



# Important notes: 
* This version is supposed works both for single as well as multi-site data. 
* Main_Sample_info_table_CSV_full_path: This is the path to a csv file that has subjects' Ids, and sex, age information, in addition to other columns containing values for all the other confounders and the behavioural measures of interest.
# Optional arguments: 
* Leave the "Base_Sample_name" empty. This will then read files in BIDS format. 
* `In addition: I have defined a custom columns for excluding subjects, according to the diagnosis table. `
`The exclusion is either 'loose' or 'restrict', depending on excluding participants based on only current or also previous psychiatric episodes (such as depression, ...) and/or drug consumption, respectively. `
* Other_important_variable: refers to the name of a column in the "Main_Sample_info_table", which refers to the variable that is available for all participants under study. Examples of such variable can be a column of QC, where all participants with acceptable MR-images are coded as "1" and the row is empty for the participants that need to be excluded. 
* Confounders_txt_file: This is the path to the text-file that lists names of all confounding variables.
These variables are then selected from the table and the associations are always corrected for these variables. _each line is a separate variable name_
* Diagnosis Criteria: as mentioned above this is the name of column: loos or strict. If you do not have this column in your data leave this empty. 
* subsampling_scripts_base_dir: this is a temporary field, referring to the location of the "Mod_01_binning_shahrzad.py". 
* gender and age column names: Here it explicitly asks for the name of the columns, from your table, referring to gender and age of participants. This is needed, as the program "Mod_01_binning_shahrzad.py" tries to generate splits of your data that are age and sex matched. 
* ROI_full_path: Path to a text file that contains in each line full path of the ROI, for which behavioural profiling is desired. 
* what_to_extract: How to summarise gray matter volume of each ROI. mean or median. 
* num_parallel_jobs: how many jobs (ROIs) do you want to run in parallel. 
* Image_top_DIR: this is the main imaging directory, which contains for each participant a folder with preprocessed T1-weighted MRI. The preprocessing is done using CAT12.5. 
* Cog_list_for_profiling: This is the path to a text file, with names of the cognitive tests and behavioural measures from the "Main_Sample_info_table". _each line is a separate variable name_
* correlation_method: the choice is either: 'pearson' or 'spearman' or 'sPartial' (i.e. spearman partial) or 'linear_regression'. 
_**Recommended: 'spearman' or 'sPartial'**_
* alpha: the alpha value for generation of confidence interval (CI): CI = 100*(1 -alpha*2)
_**Recommended: 0.05**_
* n_boot: number of bootstrap samples to generate the CI. 
* OUTPUT_type: Figure Or csv
* percent_top_corr: How many top correlating behavioural scores shall be presented in the results. 
_**eg.: 25**_