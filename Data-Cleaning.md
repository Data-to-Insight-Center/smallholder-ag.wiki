# Data Cleaning

Data cleaning module performs data variable merging, data cleaning and data comparison for a given data. There are scripts to support these operations. Below is the folder structure of data cleaning module.

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/folder-structure.png"/>

Before running the script, you need to install the below python libraries one by one using pip command in your command prompt.

* **_sudo pip install pandas_**
* **_sudo pip install xlsxwriter_**
* **_sudo pip install xlrd_**
* **_sudo pip install inflect_**

### Description
Data cleaning folder has two sub folders, 'scripts' and 'data files'. There are python scripts within the 'scripts' subfolder that perform the functions like merge, clean and compare. 'data-files' subfolder contains the input of excel files which actually need to be merged and cleaned. When you download, you will see 'data-files' subfolder with a dummy input file. You need to move your excel files into the 'data-files' folder and replace the dummy file to perform the functions.
 
The general order of running scripts would be merging(merge-variables.py), cleaning(data-cleaning.py) and comparing(diff.py). If you already have the merged file or you don't want to merge some specific variables from one pager data csv file, then you can do the data cleaning directly. Before you run the script, always check the config script parameter values and change it accordingly _(see modify config parameters below)_. 

Type the below commands in your command prompt to run the scripts.
* **_python merge-variables.py_**
* **_python data-cleaning.py_**
* **_python diff.py_**

When you run the python scripts one by one, it will create separate excel files inside of the output folder based on the script which you have run. If its a large file it takes some time to perform operation to get complete.


### Modify config file parameters if needed.
 
<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/config.png"/>

Above is a screenshot of config file. If you are running the python scripts in order (merge-variables.py, data-cleaning.py and diff.py), specify the exact file name to which you are going to perform the functions in the config parameters, 'file_merge_variables' and 'input_excel_file_name'. For example, if your input file name is Zambia.2016-2017.Growing.rain.storage.maize-buying.xlsx, your 'file_merge_variables' should specify Zambia.2016-2017.Growing.rain.storage.maize-buying while your 'input_excel_file_name' should specify Zambia.2016-2017.Growing.rain.storage.maize-buying.merged _(see the screenshot above)_. 

In case, if you already have the merged file, then you do not need to change 'file_merge_variables'. You can specify your file name only in 'input_excel_file_name' to run the scripts. 


### Steps to follow.

* Copy the input files into the "data-files" directory. (Ex: Zambia.2016-2017.Growing.rain.storage.maize-buying.xlsx)

* Double check the config file.

* Go to scripts folder and run merge-variables.py script (python merge-variables.py). It will create merged excel file in the output folder and copy the same file into data-files directory.

* Run data-cleaning.py script (python data-cleaning.py). It will create cleaned excel file into the output folder.

* Run diff.py script (python diff.py). It will create compared excel file into the output folder. This file tells which are the values got changed when data cleaning processed.

* Use the data cleaning output file for the further analysis.

