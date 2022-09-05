
* In general, we should avoid using groupByKey as much as possible.   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/data_partition.png" 
alt="data_partition" 
height="300px"/>

### Operations which would benefit from partitioning   

* Join
* leftOuterJoin
* rightOuterJoin
* groupByKey
* reduceByKey
* combineByKey
* lookup 

### how reduceByKey benefits from partitioning    

* Running reduceByKey on a pre-partition RDD will cause all the values for each key to be computed locally on a single machine, requiring only the final, locally reduced value to be sent from each worker node back to the main. 

## Operations which would be affected by partitioning   

* Operations like map could cause the new RDD to forget the parent's partitioning information, as such operations could, in theory, change the key of each element in the RDD.

* General guidance is to perfer mapValues over map operation.     
