                                     ICP2
Problem statement?
1.Counting the frequency of words in the given input with MapReduce algorithm?
2.Counting the frequency of odd number and even numbers in the given input with MapReduce algorithm?
3.Bonus points:
  Using use case 1 Count the frequency of characters in the given input with MapReduce algorithm?

Features:
Tools:
Intelliji
cloudera

Inputs:
[input1](https://github.com/Anushad4/Hadoop-spark/blob/master/icp2/intelliji%20outputs/1.jpg)
[input2](https://github.com/Anushad4/Hadoop-spark/blob/master/icp2/intelliji%20outputs/2.jpg)

Outputs:
[output1](https://github.com/Anushad4/Hadoop-spark/blob/master/icp2/intelliji%20outputs/3.jpg)
[output2](https://github.com/Anushad4/Hadoop-spark/blob/master/icp2/intelliji%20outputs/4.jpg)

Configurations:
For wordcount program,i had used same source code given in sheet.but,I have changed java code in mapper phase ,for evenodd count program. 
int w = Integer.parseInt(itr.nextToken().toString());
                if (w % 2 == 0)
                    word.set("even");
                else
                    word.set("odd");


Limitations:


References:
https://www.youtube.com/watch?v=kF-63_2e1Kk
https://www.rajcevic.org/hadoop/java/mapreduce/2014/07/31/sum-of-even-and-odd-numbers-in-hadoop.html


