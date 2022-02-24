Analysis indices are simple a json list of date and file pairs. The frontend uses this to create the list of available analyses and then download the corresponding csv file for the selected date.

The standard pipeline will update the index with the latest analysis when complete without errors, subsequent views on the website will then show that analysis.

The current index used is the monthly index found at
https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/monthly_models.json

Alternative indexes can be used by altering the index file the front end points to.