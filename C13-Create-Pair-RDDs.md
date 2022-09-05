## Create Pair RDDs    

* Return Pair RDDs from a list key value data structure called tuple.   

* Turn a regular RDD into a Pair RDD.  

## Get Pair RDDs from tuples    

* Java doesn't have a built-in tuple type, so Spark's Java API allows users to create tuples using the Scala. Tuple2 class.    

```
Tuple2<Integer,String> tuple = new Tuple2<>( 12, "value" );
Integer key = tuple._1();
String value = tuple._2();
```
 
* [PairRddFromTupleList Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/create/PairRddFromTupleList.java)   

* [PairRddFromRegularRdd Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/create/PairRddFromRegularRdd.java)     