## groupByKey    

* A common use for Pair RDD is grouping our data by key. For example, viewing all of an account's transactions together.       

* If our data is already keyed in the way we want, groupByKey will group our data using the key in our Pair RDD.    

* Let's say, the input pair RDD has keys of type K and values of type V, if we call group by key on the RDD, we get back a Pair RDD of type K, and Iterable V.     

```
public JavaPairRDD<K, Iterable <V>> groupByKey()  
```

* [AirportsByCountry Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/groupbykey/AirportsByCountry.java)    

groupByKey + [reduce, map, mapValues]      

can be replaced by one of the per-key aggregation functions such as reduceByKey   

* [GroupByKey Vs ReduceByKey Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/groupbykey/GroupByKeyVsReduceByKey.java)    


<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/reducebykey_vs_groupbykey.png" 
alt="reducebykey_vs_groupbykey" 
height="400px"/>  
