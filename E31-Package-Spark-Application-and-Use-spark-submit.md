# Package Spark Application and Use spark-submit        

## Package Spark application && Use spark-submit     

### Steps    
1. Download Spark distribution to our local box.   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/cluster_spark_download.PNG" 
alt="cluster_spark_download" 
height="300px"/> 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/cluster_jar_file.PNG" 
alt="cluster_jar_file" 
height="150px"/> 

2. Export our Spark application to a jar file.   
* Package Dependencies    
  - If your program imports any libraries that are not in the org.apache.spark package or part of the language library, you need to ensure that all your dependencies are present at the runtime of your Spark applications.      
  - When you submit an application to Spark, it must ship with its entire transitive dependency graph to the cluster.      
  - It's common practice to rely on a build tool to produce a single large JAR containing the entire transitive dependency graph of an application.  

```
jar {
    zip64 true
    archiveName = "StackOverFlowSurvey-spark.jar"
    from {
        configurations.compile.collect {
            it.isDirectory() ? it : zipTree(it)
        }
    }
    manifest {
        attributes 'Main-Class': 'com.sparkTutorial.sparkSql.StackOverFlowSurvey'
    }

    exclude 'META-INF/*.RSA', 'META-INF/*.SF','META-INF/*.DSA'

}
```   
[build.gradle](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/build.gradle)

* Run the Gradle file    
```
$ ./gredlew jar
:complileJava
:processResource UP-TO-DATE  
:classes
:jar

BUILD SUCCESSFUL    

Total time: 12.873 secs  
```

* Copy JAR file     
```
$ cp build/libs/StackOverFlowSurvey-spark.jar ../../SparkJob/
```

* Copy Input File     
```
$ mkdir in 
$ cp in/2016-stack-overflow-survey-responses.csv ../../in/SparkJob/
```


3. Submit our application to our local Spark cluster through spark-submit script.    

```
$ ./spark-2.1.0-bin-hadoop2.7/bin/spark-submit StackOverFlowSurvey-spark.jar
```

## Running Spark Application on a Cluster   

* The user submits an application using spark-submit.

* spark-submit launches the driver program and invokes the main method specified by the user. 

* The driver program contacts the cluster manager to ask for resources to start executors. 

* The cluster manager launches executors on behalf of the driver program.

* The driver process runs through the user application. Based on the RDD or dataset operations in the program, the driver sends work to executors in the form of tasks.

* Tasks are run on executor processes to compute and save results. 

* If the driver's main method exits or it calls **SparkContext.stop()**, it will terminate the executors.  

## spark-submit options 

```
./bin/spark-submit --executor-memory 20G --total-executor-core 100 /path/to/example.jar
```

## Benefits of spark-submit     

* We can run Spark applications from a command line or execute the script periodically using a Cron job or other scheduling service.

* spark-submit script is an available script on any operating system that supports Java. You can develop your Spark application on Windows machine and upload the JAR file to a Linux cluster and run the spark-submit script on the Linux cluster.   



