                                                   spark icp4
Problem statement:
1.Spark Streamingusing Log File Generator: Spark Streaming using log file generator. Use the instructions in the slides
2.Spark Streamingfor TCP Socket: Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.

Features:
Task1:
I have used lorem textfile to generate logs ,in which random generation of text into them by using while loop in file.scala.file,in logstream for streaming purpose i have used textfilestream() and check point for every batch after 10seconds which was parsed to streaming context.
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/logic%20for%20file.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/streaming%20context%20.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/console%20output1.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/console%20output2.png)

Task2:
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/logic%20for%20task2.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/input%20to%20the%20port.png)
![](https://github.com/Anushad4/Hadoop-spark/blob/master/sparrk%20icp4/screenshots/console%20output.png)

Configurations:i have changed code a bit to get logs instead of getting entire text into logs as random and tolist().
limitations:
i got trouble in generating logs using streaming context
references:
https://www.quora.com/Can-we-read-data-from-local-Linux-non-HDFS-folder-for-spark-streaming

https://alvinalexander.com/scala/how-to-open-read-text-files-in-scala-cookbook-examples

videolink:
https://youtu.be/xJmNqkcldlc