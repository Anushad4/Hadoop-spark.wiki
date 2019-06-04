Installations:
cloudera - using terminal,Hue for visulization,mozilla as a browser.
virtual box.

Basic commands used in Hadoop:
pwd = present working directory
-mkdir = creating a directory
-ls = display list of items
-copyfromlocal = copying a file from local system to hdfs
-appendtofile = combining files content
-cat = displaying content of file

Commands:
hadoop fs -ls /
hadoop fs -mkdir icp1
hadoop fs -copyFromLocal '/home/cloudera/downloads/shakespeare.txt' /home/cloudera/icp1
hadoop fs -appendToFile '/home/cloudera/downloads/wordlist.txt' /home/cloudera/icp1/shakespeare.txt
hadoop fs -cat '/home/cloudera/icp1/wordlist.txt'

[commands](https://github.com/Anushad4/Hadoop-spark/blob/master/ICP1/commands.png)
[Hue images](https://github.com/Anushad4/Hadoop-spark/blob/master/ICP1/output1.png)
[Hue image2](https://github.com/Anushad4/Hadoop-spark/blob/master/ICP1/output2.png)


