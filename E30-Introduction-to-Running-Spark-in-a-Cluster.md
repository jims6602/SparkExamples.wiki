# Introduction to Running Spark in a Cluster     

* run in IntelliJ IDEA in Spark **local mode**.    

* scale computation by adding more spark nodes and running in the **cluster mode**.  

* Writing applications for parallel cluster execution uses the same API.     

* The Spark programs we have written so far can on a cluster out of the box. This allows us to rapidly prototype our Spark applications on smaller datasets locally, then run unmodified code against a large dataset and potentially on a large cluster.    

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/cluster_manager.PNG" 
alt="cluster_manager" 
height="300px"/> 

## Cluster Manager    

* The cluster manager is a pluggable component is Spark.  

* Spark is packaged with a built-in cluster manager called the Standalone cluster manager.   

* There are other types of Spark manager main such as   
     - Hadoop Yarn    
            - Resource management and scheduling tool for a Hadoop MapReduce cluster.
     - Apache Mesos   
            - Centralized fault-tolerant cluster manager and global resource manager for your entire data center.
* The cluster manager abstracts away the underlying cluster environment so that you can use the same unified high-level Spark API to write Spark program which can run on different clusters. 

* Spark provides a single script you can use to submit your application to it called spark-submit.   


 