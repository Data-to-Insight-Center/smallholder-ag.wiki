# Data Cleaning

Data cleaning module is doing data variable merging, data cleaning and data comparison for a given data. There are scripts they support these operations. Below is the folder structure of data cleaning scripts.

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/folder-structure.png"/>

You have to install below python libraries one by one before run the script using pip command in your command prompt.

* sudo pip install pandas
* sudo pip install xlsxwriter
* sudo pip install xlrd
* sudo pip install inflect

In the scripts folder, there were python scripts that will do the merging, cleaning and reviewing/comparing once you ran the scripts. It will create separate excel files inside of the output folder based on the script which you have ran. “data-files” folder contain the input of excel files which actually need to clean and merge.

Normally the order of running scripts would be merging(merge-variables.py), cleaning(data-cleaning.py) and reviewing(diff.py). If you don't want to merge some specific variables from one pager data csv file, then you can start data cleaning directly. Before you run the script always check the config script parameter values and change it if needed. 

Place the excel file which you need to clean into the “data-files” folder and go to the config.py and double check the values of attributes and run the script.

Once you move to the data-cleaning/scripts directory run these commands one by one to perform the every operations in order. If its a large file it takes some time to perform operation to get complete. Once the first operation completes run the next command likewise do the rest.

* python merge-variables.py
* python data-cleaning.py
* python diff.py

### Modify config file parameters if needed.
 
<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/config.png"/>

Above is the screenshot of config file. Go to that file and give the exact file name which you are going to do the merge or data cleaning under the given attributes(file_merge_variables, input_excel_file_name)


### Steps to follow.

* Copy the input files into the "data-files" directory. (Ex: Zambia.2016-2017.Growing.rain.storage.maize-buying.xlsx)

* Double check the config file.

* Go to scripts folder and run merge-variables.py script (python merge-variables.py). It will create merged excel file in the output folder and copy the same file into data-files directory.

* Run data-cleaning.py script (python data-cleaning.py). It will create cleaned excel file into the output folder.

* Run diff.py script (python diff.py). It will create compared excel file into the output folder. This file tells which are the values got changed when data cleaning processed.

* Use the data cleaning output file for the further analysis.

