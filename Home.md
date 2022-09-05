Welcome to the SparkExamples wiki!

****
## Opening Spark Shell  

### Change Directory
```
C:\Users\john_>cd C:\Users\john_\area
```
### See contain of Directory   
```
C:\Users\john_\area\dir
 Directory of C:\Users\john_\area

05/15/2019  06:07 PM    <DIR>          .
05/15/2019  06:07 PM    <DIR>          ..
05/15/2019  06:07 PM            28,676 CLEVELAND.txt
               1 File(s)         28,676 bytes
               2 Dir(s)  526,210,027,520 bytes free
```

### Start Spark Shell   
```
C:\Users\john_\area>spark-shell

Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 2.4.3
      /_/

```

### Running Spark Commands    

```
scala> val textFile = sc.textFile("CLEVELAND.txt")
textFile: org.apache.spark.rdd.RDD[String] = CLEVELAND.txt MapPartitionsRDD[1] at textFile at <console>:24

scala> textFile.count()
res0: Long = 27

scala> textFile.take(10)
res1: Array[String] = Array(Moses Cleveland had forty one surveyors under him when he came as the agent of the Connecticut Land Company to survey the Western Reserve. He was not a surveyor himself, but he owned a large block of shares in the company and was personally interested in the enterprise. He was a lawyer capable of drawing a contract that would stand, but not capable of running a line. If history could record or its pages tell the whole story there would appear the statement that his troubles with the force under him in the difficult and dangerous task before them, his worries in carrying forward the work to completion, required as much diplomacy to surmount or at least the same quality as that displayed by Lincoln in dealing with the Border States at the outbreak of the Rebell...
```

## References    

* [Apache Spark - tutorialspoint](https://www.tutorialspoint.com/apache_spark/)   
* [Install Apache Spark and Scala on Windows - Frank Kane](https://www.youtube.com/watch?v=WlE7RNdtfwE)  











   



