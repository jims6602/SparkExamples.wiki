## Dataset     

* The Dataset API, released since Spark 1.6, it provides:
- the familiar object-oriented programming style 
- compile-time type safety of the RDD API 
- the benefits of leveraging schema to work with structured data 

* A dataset is a set of structured data, not necessarily a row but it could be of a particular type.

* Java and Spark will know the type of the data in a dataset at compile time. 

## DataFrame and Dataset    

* Starting in Spark 2.0, DataFrame APIs merge with Dataset APIs.

* Dataset takes on two distinct APIs characteristics: a strongly-typed API and an untyped API.

* Consider DataFrame as an untyped view of a Dataset, which is a Dataset of Row where a Row is a generic untyped JVM object. 

* Dataset, by contrast, is a collection strong-typed JVM objects. 


