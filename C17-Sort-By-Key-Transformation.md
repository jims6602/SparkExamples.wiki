### Sort Pair RDD    

* We can sort a Pair RDD as long as there is an ordering defined on the key.    

* Once we have sorted our Pair RDD, any subsequent call on the sorted Pair RDD to collect or save will return us ordered data.   

#### sortByKey in reverse order       

```
public org.apache.spark.api.java.JavaPairRDD<K,V> sortByKey( booolean ascending )
wordsPairRdd.sortByKey(true);
```

#### custom comparator     

```
public org.apache.spark.api.java.JavaPairRDD<K,V> sortByKey( java.util.Comparator<K> comp)

countPairRdd.sortByKey(( a,b) -> Math.abs(a) - Math.abs(b) ) ;
```
### Exercise    
* Sorted numbe of Bedrooms problem:      
- The number of bedrooms is the key      
- Can call sortByKey on the Pair RDD         

    
* What if we want to sort the resulting RDD by the number of bedrooms so that we can see exactly how the price chagnes while the number of bedrooms increase ?

* [AverageHousePrice Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/sort/AverageHousePrice.java)  

### Exercise      
* Sorted Word Count problem:
- The count for each word is the value not the key of the Pair RDD     
- We can not use sortByKey directly on the count 

* [SortedWordCount Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/sort/SortedWordCount.java)  


### Solution:      
1. Flip the key value of the word count RDD to create a new Pair RDD with the key being the count and the value being the word.    
2. Do sortByKey on the intermediate RDD to sort the count.
3. Flip back the Pair RDD again, with the key back to the word and the value back to the count. 
