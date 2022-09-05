# Actions    

* Actions are the operations which will return a final value to the driver program or persist data to an external storage system.    

* Actions will force the evaluation of the transformations required for the RDD they were called on.     

## Common Actions in Spark    

### collect  

* Collect operation retrievers the entire RDD and returns it to the driver program in the form of a regular collection or value.

* If you have a String RDD, when you call collect action on it, you would get a list of strings.

* This is quite useful if your spark program has filtered RDDs down to a relatively small size and you want to deal with it locally.  

* The entire dataset must fit in memory on a single machine as it all needs to be copied to the driver when the collect action is called. So collect action should NOT be used on large datasets. 

* Collect operation is widely used in unit tests, to compare the value of our RDD with our expected result, as long as the entire contents of the RDD can fit in memory.

* [collect Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/collect/CollectExample.java)

### count  

* If you just want to count how many rows in an RDD, the count operation is a quick way to do that. It would return the count of the elements.

* [count Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/counts/CountExample.java)

### countByValue 

* countByValue will at unique values in each row of your RDD and return a map of each unique value to its count. 

* countByValue is useful when your RDD contains duplicate rows, and you want to count how many of each unique row you have.

* [countByValue Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/counts/CountExample.java)
### take  

```
List<String> words = wordRdd.take(n);
```

* take action takes n elements from an RDD.

* take operation can be very useful if you would like to take a peek at the RDD for unit tests and quick debugging.

* take will return n elements from the RDD and it will try to reduce the number of partitions it accesses, so it is possible that the take operation could end up giving us back a biased collection, and it doesn't necessarily return the elements in the order we might expect.

* [take Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/take/TakeExample.java)   

### saveAsTextFile  

```
airportsNameAndCityRdd.saveAsTextFile( "out/airports.text");
```  
* saveAsTextFile can be used to write to write data out to a distributed storage system such as HDFS or Amazon S3, or even local file system.

### reduce  

```
Integer product = integerRdd.reduce(x,y) -> x * y);
```
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/Action_reduce.PNG" 
alt="Action_reduce" 
height="150px"/> 

* reduce takes a function that operates on two elements of the type in the input  RDD and returns a new element of the same type. It reduces the elements of this RDD using the specified binary function.  

* This function produces the same result when repetitively applied on the same set of RDD data, and reduces to a single value.

* With reduce operation, we can perform different types of aggregations. 

* [reduce  Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/reduce/ReduceExample.java)     
 

