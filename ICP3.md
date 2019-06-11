                                              Icp3
Problem statement:

1.Matrix Multiplication in Map Reduce?
Bonus points:
1.Breadth First Search and Depth First Search in Graph using Map Reduce?

Features:
Input: 
[m matrix](https://github.com/Anushad4/Hadoop-spark/blob/master/icp3/multiply/input/m)
[n matrix](https://github.com/Anushad4/Hadoop-spark/blob/master/icp3/multiply/input/n)

Code:
Main java file:
If input elements are not greater than or equal to 2 then display an error message.Creating configuration object to set dimensions as m,n,p.creating a java object as job to hold inputformat,outformat,mapper class,reducer class.... 

Mapper java file:
In if condition 2 tuples.1 had created by passing i and k i,e is using dimensions of m,p of values in it and 2 tuple had.  created by parsing name of matrices,j and values.In else statement,tuple had created by parsing name of another matrix,j,k,values in it.

Reducer java file:
In this file,By using hashmap creating two matrices as A and B as shuffle phase.and adding the sum of products that were taken as input from map phase.

Output:
[output image](https://github.com/Anushad4/Hadoop-spark/blob/master/icp3/multiply/output/part-r-00000)

Limitations:
If we remove split method,it displays an error.
 
References:
http://www.ehadoopinfo.com/2017/10/mr5-matrix-multiplication-using.html
https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/



 