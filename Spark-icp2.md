                                Spark icp2
Problem statement:
1.Merge Sort AlgorithmMerge Sort is a Divide and Conquer algorithm. It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves. The merge () function is used for merging two halves. The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one.
2.Breadth First SearchImplement Breadth First Search in Graph in Apache Spark

Features:
Task 1:
Merge sort
code:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp2/src/main/scala/outputs/Dividing%20list%20into%20two%20halves%20.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp2/src/main/scala/outputs/merging%20two%20lists.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp2/src/main/scala/outputs/merge%20sort%20output.png)

Task2:
BFS:Here is the code for bfs, when i BFS(1,g)indicates that from vertix 1 to end  vertix by using graph..as output.
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp2/src/main/scala/outputs/bfs%20code.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp2/src/main/scala/outputs/bfs%20output.png)

Configurations: 
I have used flatten for bfs and foldleft for dfs
limitations:
By parsing function using spark context
references:
https://codereview.stackexchange.com/questions/29699/bfs-and-dfs-in-scala


