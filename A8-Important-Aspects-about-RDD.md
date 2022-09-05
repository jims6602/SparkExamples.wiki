## RDDs are Distributed

* Each RDD is broken into multiple pieces called partitions, and these partitions are divided across the clusters.  

* This partitioning process is done automatically by Spark, so you don't need to worry about all the details that how your data is partitioned across the cluster.    

## RDD's are Immutable   

* They cannot be changed after they are created.

* Immutability rules out significant set potential problems due to updates from multiple threads at once. 

## RDDs are Resilient    

* RDDs are a deterministic function of their input. A deterministic function always returns the same results if given the same input values. A nondeterministic function may return different results every time it is called, even when the same input values are providedThis plus immutability also means the RDDs part can be recreated at any time. 

* In case of any node in the cluster goes down, Spark can recover the parts of the RDDs from the input and pick up from where it left off.

* Spark does the heavy lifting for you to make sure that RDDs are fault tolerant.   

