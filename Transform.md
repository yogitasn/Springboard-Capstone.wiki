#Occupancy Historic Transformations

Historic dataset (2012-2017)
* Use StructField/StructType to convert columns to specific data types
* Convert 'occupancydatetime' to specific dateformat using pyspark date format
* Generate date dimensions day_of_week, month
* Save the final occpancyfact and date_dim dataframe into parquet files
* Record the processing status in a Postgres table for one- time processing of historic dataset for each year. Logic is in place to check the job status of historic dataprocessing and accordingly process the dataset.

Historic dataset (2018-2021)
* Use StructField/StructType to convert columns to specific data types
* Convert 'occupancydatetime' to specific dateformat using pyspark date format
* Remove parenthesis from the Location column and split the column into Latitude and Longitude column
* Remove non-word-charactor like comma from the station_id column and convert the column into IntegerType
* For the current year, apply a check to load only delta records based on last processed paid occupancy date.
* Generate date dimensions day_of_week, month
* Record the processing status in a Postgres table for one- time processing of historic dataset for each year from 2018-2020. Logic is in place to check the job status of historic dataprocessing and accordingly process the dataset. For the current year 2021, store the status and the last date processed.

Blockface dataset
* Use StructField/StructType to convert columns to specific data types
* Use UDF to convert the wkd_start1,2,3 & wkd_end1,2,3 & sat_start1,2,3 & sat_end1,2,3 from minutes to time format like '08:00:00'




