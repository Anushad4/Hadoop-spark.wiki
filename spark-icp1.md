Problem statement:
1.Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. Present your use case in map reduce paradigm as shown below (for word count).
2.Secondary sorting is used to sort the values in the reducer phase. Take any input of your interest and perform secondary sorting on it. 
Bonus:
Looking at the word count example above, count the frequency of characters Implement the example using character count in the given input with MapReduce algorithm.

Features:
task1 and bonus:
I have used transformations as MAP,FLATMAP,FILTER,SORTBYKEY....and actions as COLLECT,COUNT
![CODE](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/WordCount_Latest/src/main/scala/charcount.scala)
![INPUT FOR TASK1](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/WordCount_Latest/input.txt)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/WordCount_Latest/input1)

OUTPUTS:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/char1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/char2.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/count1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/count2.png)

task2:
I have used transformations as MAP,GROUPBYKEY,SORTBYKEY and actions as FOREACH.
![CODE](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/WordCount_Latest/src/main/scala/secondarysort.scala)
![INPUT FOR TASK2](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/WordCount_Latest/input2.txt)

OUTPUTS:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp1/WordCount_Latest/Output7/part-00000)

Limitations:
I faced difficulty in inverted index concept.
References:
https://stdatalabs.com/2017/02/mapreduce-vs-spark-secondary-sor/
https://www.quora.com/What-is-secondary-sort-in-Hadoop-and-how-does-it-work
https://www.oreilly.com/library/view/data-algorithms/9781491906170/ch01.html
