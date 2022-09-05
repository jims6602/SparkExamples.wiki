### Join Operations     

* Join operation allows us to join two RDDs together which is probably one of the most common operations on a Pair RDD.

* Joins types: leftOuterJoin, rightOuterJoin, crossJoin, innerJoin, ect 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/inner_join.PNG" 
alt="inner_join" 
height="300px"/>   

* However sometimes we want the keys in our result as long as they appear in one the RDD. For instance, if we were joining customer information with feedbacks, we might not want
to drop customers if there were not any feedbacks yets.

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/outer_join.PNG" 
alt="inner_join" 
height="300px"/>    


* [JoinOperations Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/join/JoinOperations.java)     


### Best Practices      

* If both RDDs have duplicate keys, join operation can dramatically expand the size of the data. It's recommended to perform a distinct or combineByKey operation to reduce the keyspace if possible. 

* Join operation may require large network transfers or even create data sets beyond the capability to handle.

* Joins, in general, are expensive since they require that corresponding keys from each RDD are located at the same partition so that they can be combined locally. If the RDDs do not have known partitioners, they will need to be shuffled so that both RDDs share a partitioner and data with the same keys lives in the same partitions.     

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/shuffled_hash_join.PNG" 
alt="shuffled_hash_join" 
height="300px"/>   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/avoid_shuffle.PNG" 
alt="avoid_shuffle" 
height="300px"/> 


