                                                ICP5
Problem statement:
1.Use Sqoop to import and export mySQL Tables to HDFS.
2.Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
3.Perform three queries from databases

Features:
Part1:
commands and outputs:
![1 command](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/2.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/3.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/4.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/5.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/6.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/7.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task1/part2.png)
Part2:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/hive-sql%20output.jpeg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/importing%20hive-sql.jpeg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/importing%20sql%20to%20hive.jpeg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/inserting%20data%20to%20sql.jpeg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/output%20from%20sql%20toi%20hive.jpeg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/show%20tables%20used%20in%20icp3.jpg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/sql-hive%20creation.jpeg)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task2/table%20tempo%20in%20sql.jpeg)
Part3:
i have created a table in sql and load the data by using command--> load data local infile <path> into tablename; and then using import command move the data from sql to hive table through sqoop.Then perform 3 queries for wordcount, statistics and identifying pattern.
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/t1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/t2.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/t3.png)

for word count query i have used command:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/w1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/wordcount%20output1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/wordcount%20output2.png)

for statistics i have used command as:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/statstics%20command.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/statastics%20output.png)

for identifying pattern i have used regular expression methods in hive i,e
regexp_extract function in hive returns the matching text item in the string or index.
-->regexp_extract(string subject, string pattern, int index);
instr function in hive to return the first occurance of the substring in your string
-->select instr(string str, string substr);
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/pattern%20command.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/icp5/task3/pattern.%202%20query.png)

Configurations:
I have used different queries to perform intuitive queries.
Limitations:
I got trouble in knowing regular expression methods usage in hive.
References:
•https://www.tutorialspoint.com/sqoop/index.htm
•https://hortonworks.com/apache/sqoop/#section_1
.http://dwgeek.com/hadoop-hive-regular-expression-functions-examples.html/