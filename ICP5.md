                                                ICP5
Problem statement:
1.Use Sqoop to import and export mySQL Tables to HDFS.
2.Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
3.Perform three queries from databases

Features:
Part1:
commands and outputs:

Part2:

Part3:
i have created a table in sql and load the data by using command--> load data local infile <path> into tablename; and then using import command move the data from sql to hive table through sqoop.Then perform 3 queries for wordcount, statistics and identifying pattern.

for word count query i have used command:

for statistics i have used command as:

for identifying pattern i have used regular expression methods in hive i,e
regexp_extract function in hive returns the matching text item in the string or index.
-->regexp_extract(string subject, string pattern, int index);
instr function in hive to return the first occurance of the substring in your string
-->select instr(string str, string substr);

Configurations:
I have used different queries to perform intuitive queries.
Limitations:
I got trouble in knowing regular expression methods usage in hive.
References:
•https://www.tutorialspoint.com/sqoop/index.htm
•https://hortonworks.com/apache/sqoop/#section_1
.http://dwgeek.com/hadoop-hive-regular-expression-functions-examples.html/