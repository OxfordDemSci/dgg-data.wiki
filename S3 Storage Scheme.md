This reflects the current data structure, but it is in need of a more thorough restructuring so details may soon change.

# Data folder
Most collection data is stored under the data folder
## Daily collections
Daily collections are stored in a folder with the ISO date string as the name. Contained inside typically will be the json storing the raw collection data, a log file, input csvs generated from the collection, and model output csvs.
Any stored analyses use data from the date indicated in the filename, typically only the current day. Some older monthly analyses are stored on the first or last day of the month and indicate a monthly analysis when the filename contains only a month. Daily analyses using DAU are also usually present.

| Key                                                           | Contents               | Object URL |
|---------------------------------------------------------------|------------------------|------------|
| data/2021-02-10/2021-02-10T00.00.05.864486.log                | Collection logfile     | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/2021-02-10T00.00.05.864486.log |
| data/2021-02-10/store_2021-02-10.json                         | Collection store       | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/store_2021-02-10.json          |
| data/2021-02-10/mau_counts_2021-02-10.csv                     | Collection mau csv     | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_counts_2021-02-10.csv |
| data/2021-02-10/mau_Digital_Gender_Gap_Dataset_2021-02-10.csv | Intermediate input csv | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_Digital_Gender_Gap_Dataset_2021-02-10.csv |
| data/2021-02-10/mau_monthly_model_2_2021-02-10.csv            | Model output using MAU | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_monthly_model_2_2021-02-10.csv |
| data/2021-02-10/mau_monthly_model_2_2021-02-10_fits.csv       | Model fits using MAU   | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_monthly_model_2_2021-02-10_fits.csv |

## Monthly analyses
Monthly analyses, multiple collections are combined and the MAU used is an average value.

| Key                                               | Contents               | Object URL |
|---------------------------------------------------|------------------------|------------|
| data/2021-02/mau_monthly_model_2_2021-02.csv      | Model output using MAU | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02/mau_monthly_model_2_2021-02.csv |
| data/2021-02/mau_monthly_model_2_2021-02_fits.csv | Model fits using MAU   | https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02/mau_monthly_model_2_2021-02_fits.csv |

## Experimental collections
Most experimental collections are stored in country folders as zip archives containing all data from a particular collection. Archiving reduces the S3 storage costs but requires scripts to unpack the data before use.
An example AF collection containing regional and city data:

https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/AF/2021/9/1/AF_collection_2021-09-01.zip

Collections also available for large numbers of African countries at the regional level.
