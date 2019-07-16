                                  spark icp5
Problem statement:
1.Import the dataset as a csv file and create data frames directly on import than create graph out of the data frame created.
2.Concatenate chunks into list & convert to DataFrame
3.Remove duplicates
4.Name Columns
5.Output DataFrame
6.Create vertices
7.Show some vertices
8.Show some edges
9.Vertex in-Degree
10.Vertex out-Degree
11.Apply the motif findings.

Bonus:
1.Vertex degree
2.what are the most common destinations in the dataset from location to location.
3. what is the station with the highest ratio of in degrees but fewest out degrees. As in, what station acts as almost a pure trip sink. A station where trips end at but rarely start from.
4.Save graphs generated to a file.

Dataset:
https://umkc.box.com/s/1drojp9ndqhlpee0gdvuvwuygk8phdyb

Features:
Adding dependencies:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/adding%20deependencies.png)
Task:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/query1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/query2.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/query3.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/renaming%20columns%20query.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/opdf:query.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/vertices%20and%20edges.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/indeg:outdeg.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/motifs.png)

Outputs:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/removing%20duplicates%20and%20vertices.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/edges%20output.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/opdf.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/indeg:outdeg%20op.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/motifs:op.png)

Bonus:
1.![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/bonus1.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/bonus1:op.png)

2.![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/toptrips%20query.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/toptrips%20output.png)

3.![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/bonus3.png)
output:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/spark%20icp5/screenshots/bonus3:op.png)

4.the files are stored in the name of vertices and edges.

Configurations:
adding jars to sbt

references:
https://docs.databricks.com/spark/latest/graph-analysis/graphframes/graph-analysis-tutorial.html