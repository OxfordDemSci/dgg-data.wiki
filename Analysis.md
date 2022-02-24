# Preprocessing

Data stores are downloaded from the bucket in json format. (WIP switching to downloaded count csvs). The json format is converted to the count csv format and ratio columns are calculated (women/men). If the smartphone owners column is not available (older removed behaviour key) then this column is created from `"Facebook access (mobile): smartphones and tablets" - "Facebook access (mobile): tablets"`. The resulting processed counts file is stored back in the bucket.

Input file example
https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/store_2021-02-10.json

Output file example
https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_counts_2021-02-10.csv

# R model

The counts file is then passed to the R model script along with the offline dataset used in fitting. The script produces a results file and a model fits file that are uploaded to the bucket. The results file is added to the [[Analysis Index]]. Further info on files can be found in [[S3 Storage Scheme]]

Output file example
https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_monthly_model_2_2021-02-10.csv
https://s3.eu-west-3.amazonaws.com/www.digitalgendergaps.org/data/2021-02-10/mau_monthly_model_2_2021-02-10_fits.csv