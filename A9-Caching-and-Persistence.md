## Persistence   

* Sometimes we would like to call actions on the same RDD multiple times. 

* If we do this naively, RDDs and all of its dependencies are recomputed each time an action is called on the RDD.

* This can be very expensive, especially for some iterative algorithms, which would call actions on the same dataset many times.

* If you want to reuse an RDD in multiple actions, you can also ask Spark to persist by calling the **persist()** method on the RDD.

* When you persist an RDD, the first time it is computed in an action, it will be kept in memory across the nodes.

* [persist Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/persist/PersistExample.java)

## Different Storage Level   
|Storage Level      | Meaning                                                                                |
| ----------------- | -------------------------------------------------------------------------------------- |
| MEMORY_ONLY       | Store RDD as deserialized Java object in the JVM. If the RDD does not fit in memory, some partitions will not be cached and will be recomputed on the fly time they're needed. This is the default level. |
| MEMORY_AND_DISK   | Store RDD as deserialized Java object in the JVM. If the RDD does not fit in memory, store the partitions that don't fit on a disk, and read them from there when they're needed. |  
| MEMORY_ONLY_SER (Java and Scala)  | Store RDD as serialized Java objects (one-byte array per partition). This is generally more space-efficient that deserialized objects, especially when using a fast serializer, but more CPU-intensive to read. |  
| MEMORY_ONLY_DISK_SER (Java and Scala)  | Similar to MEMORY_ONLY_SER, but spill partitions that don't fit in memory to disk instead of recomputing them on the fly each time they're needed. | 
| DISK_ONLY                         | Store the RDD partitions only on disk. |                                                             

## Which Storage Level we should choose?     

* Spark's storage levels are meant too provide different trade-offs between memory usage and CPU efficiency. 

* If the RDDs can fit comfortably with the default storage level, MEMORY_ONLY is the ideal option. This is the most CPU-efficient option, allowing operations on the RDDs to run as fast possible.

* If not, try using MEMORY_ONLY_SER to make the objects much more space-efficient, but still reasonably fast to access. 

## What would happen if you attempt to cache too much data to fit in memory?

* Spark will evict old partitions automatically using a Least Recently Used cache policy.

* For the MEMORY_ONLY storage level, Spark will recompute these partitions the next time they are needed. 

* In either case, your Spark job won't break even if you ask Spark to cache too much data.   

* Caching unnecessary data can cause Spark to evict useful data and lead to longer recomputation time.   









