                                  icp3
Problem statement:
Dataset:
https://umkc.box.com/s/xaaz45tnk2k1j51gnm2f7zt9vin9v12b

Task1:
1.Import the dataset and create data frames directly on import. 
2.Save data to file.
3.Check for Duplicate records in the dataset.
4.Apply Union operation on the dataset and order the output by CountryName alphabetically.
 5.Use Group by Query based on treatment.

Task2:
1.Apply the basic queries related to Joins and aggregate functions (at least 2)
2.Write a query to fetch 13th Row in the dataset. 

Bonus:
1.Write aparseLinemethod to split the comma-delimited row and create a Data frame
2.Show difference between SQLcontext and HiveContext using data frames.Create hive table import the dataset to hive table and import the data as data frames

Features:
Task1:
Query 1
1.loading data to df:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/loading%20data.png)
2.creating dataframes:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/creating%20dataframes.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/df1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/df2.png)

query2:
1.saving data to file using paraquet:
![](https://github.com/Anushad4/Hadoop-spark/tree/master/spark%20icp3/temp-paraquet%20)


query3:duplicates removing
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/removing%20duplicates.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/duplicates%20output.png)

query4:union of 2 dataframes
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/removing%20duplicates.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/union%20output.png)


query5:using groupby keyword on treatment column
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/groupby%20query%20on%20treatment%20column.png)
ouput:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/treatment%20output.png)

Task2:
1.join query:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/join%20query.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/joinquery%20output.png)

2.aggregate functions:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/Aggregate%20functions%20query.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/average%20on%20age%20output.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/maximum%20age%20output.png)

3.13th record:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/query%20for%2013%20row.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/13th%20record%20query.png)

Bonus:
1.code for parseline mdethod
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/bonus.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp3/screenshots/bonus%20output.png)

references:
https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-aggregate-functions.html

https://stackoverflow.com/questions/51689460/select-specific-columns-from-spark-dataframe