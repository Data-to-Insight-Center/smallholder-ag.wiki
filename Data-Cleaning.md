Data Cleaning

In smallholder-ag project we have created scripts to do the data cleaning and review data. Below is the folder structure of data cleaning scripts.

data-cleaning
	- scripts
		- config
			- config.py
		- merge-variables.py
		- data-cleaning.py
		- diff.py
	- data-files
		- Zambia.2016-2017.Growing.rain.storage.maize-buying.xlsx
		- Zambia.2016-2017.Growing Season.Full.xlsx
		- output
			- Zambia.2016-2017.Growing.rain.storage.maize-buying.merged.xlsx
- Zambia.2016-2017.Growing.rain.storage.maize-buying.cleaned.xlsx
- Zambia.2016-2017.Growing.rain.storage.maize-buying.diff.xlsx

In the scripts folder, there were python scripts that will do the merging, cleaning and reviewing once you ran the scripts. It will create separate excel files inside of the output folder based on the script which you have ran. “data-files” folder contain the excel files which actually need to clean and merge.

Place the excel file which you need to clean into the “data-files” folder and go to the config.py and double check the values of attributes and run the script.
