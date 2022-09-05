# Wiki Contents
***
### A2 Create RDDs 
1. Counts Example  
     
Package |Main File | Input File
---------- | ---------------------------------------------------------------------- | ----------
com.jims6602.rdd.counts | [CountWords.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/counts/CountWords.java) | [in/word_count.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/word_count.text)
  
_**Input File:**_

```
History is the study of the past as it is described in written documents. Events 
occurring before written record are considered prehistory. It is an umbrella term 
that relates to past events as well as the memory, discovery, collection organization, 
presentation, and interpretation of information about these events. Scholars who write 
about history are called historians.
.
.
.
``` 

_**Output File:**_     
```
Annals : 1
providing : 1
elements : 1
interpretations : 1
topical : 1
...

...
record : 1
survived. : 1
usually : 1
the : 25
Herodotus, : 1
only : 1
File created successfully
```
***
### A3 Map and Filter Transformation  

[Airports File Fields Definitions](https://github.com/jims6602/SparkExamples/blob/main/Documentation/airports-fields-definitions.png)     

#### Delimiter
If a comma is between parathesis will not be used as comma delimiter. See the below.         
[commas-delimiter](https://github.com/jims6602/SparkExamples/blob/main/Documentation/commas-delimiter.PNG)      
[SplitEx.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/code/SplitEx.java)     

1. Airports By Latitude Example       

Package |Main File | Input File
---------- | ---------------------------------------------------------------------- | ----------
com.jims6602.rdd.airports | [AirportsByLatitude.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/airports/AirportsByLatitude.java) |  [in/airports.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/airports.text)
   
2. Airports In Usa Example  
     
Package |Main File | Input File
---------- | ---------------------------------------------------------------------- | ----------
com.jims6602.rdd.airports | [AirportsInUsa.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/airports/AirportsInUsa.java) |  [in/airports.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/airports.text)

***    
### A5 Set Operations  
1. Same Hosts Example     
 
Package |Main File 
---------- | ----------------------------------------------------------------------
 com.jims6602.rdd.nasaAppacheWebLogs  | [SameHosts.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/nasaAppacheWebLogs/SameHosts.java) 

Input File | Input File
---------- | ----------
[in/nasa_19950701.tsv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/nasa_19950701.tsv) | [in/nasa_19950801.tsv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/nasa_19950801.tsv) 

2. Union Log Example   
 
Package |Main File 
---------- | ----------------------------------------------------------------------
 com.jims6602.rdd.nasaAppacheWebLogs  | [UnionLog.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/nasaAppacheWebLogs/UnionLogs.java)
 
Input File | Input File
---------- | ----------
[in/nasa_19950701.tsv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/nasa_19950701.tsv)  | [in/nasa_19950801.tsv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/nasa_19950801.tsv)  

*** 

###  A7 Actions    
* ### collect   

Package | Main File 
---------- | ----------------------------------------------------------------------
 com.jims6602.rdd.collect |[CollectExample.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/collect/CollectExample.java)

_**Output:**_
```
spark
hadoop
spark
hive
pig
cassandra
hadoop
```

*  ### count

Package | Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.rdd.counts |[CountExample](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/counts/CountExample.java)

_**Output:**_   
```
Count: 7
CountByValue:
cassandra : 1
hadoop : 2
spark : 2
hive : 1
pig : 1
```

* ### countByValue  

Package | Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.rdd.counts |[CountExample](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/counts/CountExample.java)

_**Output:**_    
```
Count: 7
CountByValue:
cassandra : 1
hadoop : 2
spark : 2
hive : 1
pig : 1
```

* ### take      

Package | Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.rdd.take |[TakeExample.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/take/TakeExample.java)

_**Output:**_    
```
spark
hadoop
spark
```  

* ### reduce 

Package | Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.rdd.reduce | [ReduceExample.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/reduce/ReduceExample.java) 
       
Note: 5 x 4 x 3 x 2 x 1 = 120       
_**Output:**_      
```
product is :120
```

### Practice Problem 


Package | Main File | Input File
---------- | ---------------------------------------------------------------------- | ---------
com.jims6602.rdd.sumOfNumbers  | [SumOfNumbersSolution.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/sumOfNumbers/SumOfNumbersSolution.java) | [in/prime_nums.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/prime_nums.text) 
  
 
_**Output:**_    
```
Sum is: 24133
``` 

**** 
   
###  A9 Caching and Persistence   

Package | Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.rdd.persist | [PersistExample.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/rdd/persist/PersistExample.java) 

No console output.     

***   

### C13 Create Pair RDDs       
1. Pair Rdd From Tuple List Example      

Package | Main File | Output File 
---------- | ---------------------------------------------------------------------- | -------------
com.jims6602.rdd.persist | [PairRddFromTupleList.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/create/PairRddFromTupleList.java)|[out/pair_rdd_from_tuple_list/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/pair_rdd_from_tuple_list/part-00000)

_**Output File**_   
```
(Lily,23)
(Jack,29)
(Mary,29)
(James,8)
``` 

Package | Main File | Output File 
---------- | ---------------------------------------------------------------------- | -------------
com.jims6602.rdd.persist | [PairRddFromRegularRdd.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/create/PairRddFromRegularRdd.java)      |[out/pair_rdd_from_regular_rdd/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/pair_rdd_from_regular_rdd/part-00000)  

Output File
```
(Lily,23)
(Jack,29)
(Mary,29)
(James,8)
```

No console output.   

****    
