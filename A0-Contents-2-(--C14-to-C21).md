### C14 Filter and MapValue Transformations on Pair RDD    

1. Airports Not In USA Example       

Package |Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.pairRdd.filter  | [AirportsNotInUsa.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/filter/AirportsNotInUsa.java)

Input File |Output File 
---------- | ----------------------------------------------------------------------
[in/airports.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/airports.text)|[out/airports_not_in_usa_pair_rdd.text/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/airports_not_in_usa_pair_rdd.text/part-00000)  

_**Output File**_
```
("Goroka","Papua New Guinea")
("Madang","Papua New Guinea")
("Mount Hagen","Papua New Guinea")
("Nadzab","Papua New Guinea")
.
.
.
``` 
2. Airports Uppercase Example  

Package |Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.pairRdd.mapValues  | [AirportsUppercase.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/mapValues/AirportsUppercase.java)

Input File |Output File 
---------- | ----------------------------------------------------------------------
[in/airports.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/airports.text)|[out/airports_uppercase.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/airports_uppercase.text) 

_**Output File**_
```
("Goroka","PAPUA NEW GUINEA")
("Madang","PAPUA NEW GUINEA")
("Mount Hagen","PAPUA NEW GUINEA")
("Nadzab","PAPUA NEW GUINEA")
.
.
.
``` 

***

### C15 Pair RDD Aggregation  

### Word count problem:      
* Key: word    
* value: the count of each word      

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.pairRdd.aggregation.reducebykey  | [CountWords.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/aggregation/reducebykey/WordCount.java)|[in/word_count.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/word_count.text)

_**Output File**_
```
thematical : 1
relates : 1
gap : 1
historians. : 1
.
.
.
``` 
  
Task: computer the average price for houses with a different number of bedrooms.      

This could be converted to an aggregation type problem of Pair RDD.      

### Average price for the different type of houses problem:     
* Key: the number of bedrooms    
* value: the average price of the property     

1. Average House Price Example   

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.pairRdd.aggregation.reducebykey | [AverageHousePrice.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/aggregation/reducebykey/housePrice/AverageHousePrice.java)  | [in/RealEstate.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/RealEstate.csv)        


1. Average Count Example   

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.pairRdd.aggregation.reducebykey |[AvgCount.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/aggregation/reducebykey/housePrice/AvgCount.java)| [in/RealEstate.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/RealEstate.csv)         

_**Output File**_
```
housePriceTotal: 
2 : AvgCount{count=123, total=3.2761834E7}
5 : AvgCount{count=31, total=2.03936E7}
7 : AvgCount{count=1, total=325000.0}
1 : AvgCount{count=11, total=1869800.0}
4 : AvgCount{count=177, total=8.557519E7}
6 : AvgCount{count=4, total=2412900.0}
0 : AvgCount{count=2, total=586900.0}
10 : AvgCount{count=1, total=699000.0}
3 : AvgCount{count=431, total=1.54755811E8}
housePriceAvg: 
2 : 266356.3739837398
5 : 657858.0645161291
7 : 325000.0
1 : 169981.81818181818
4 : 483475.6497175141
6 : 603225.0
0 : 293450.0
10 : 699000.0
3 : 359062.20649651974
``` 
****

### C16 Group By Key Transformation     

1.  Airports By Country Example  

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.pairRdd.groupbykey |[AirportsByCountry.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/groupbykey/AirportsByCountry.java)        | [in/airports.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/airports.text)         

_**Output File**_
```
"United Kingdom" : ["Belfast Intl", "St Angelo", "Belfast City",..... ]
```
2. GroupByKey Vs ReduceByKey Example

Package |Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.pairRdd.groupbykey | [GroupByKeyVsReduceByKey.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/groupbykey/GroupByKeyVsReduceByKey.java)  

_**Output File**_
```
wordCountsWithReduceByKey: [(two,2), (one,1), (three,3)]
wordCountsWithGroupByKey: [(two,2), (one,1), (three,3)]
```
*** 

### C17 Sort By Key Transformation

1. Average House Price Example     

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.pairRdd.sort | [AverageHousePrice.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/sort/AverageHousePrice.java)| [in/RealEstate.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/RealEstate.csv)  

_**Output File**_
```
0 : 293450.0
1 : 169981.81818181818
2 : 266356.3739837398
3 : 359062.20649651974
4 : 483475.6497175141
5 : 657858.0645161291
6 : 603225.0
7 : 325000.0
10 : 699000.0
``` 
2. Sorted Word Count Example 

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.pairRdd.sort|[SortedWordCount.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/sort/SortedWordCount.java)|[in/word_count.text](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/word_count.text) 

_**Output File**_
```
the : 25
of : 21
and : 14
as : 9
a : 8
to : 8
is : 7
study : 7
history : 6
discipline : 4
.
.
.
.
```
****

### C19 Join Operation       

Package |Main File  | 
---------- | ---------------------------------------------------------------------- 
com.jims6602.pairRdd.join |[JoinOperations.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/pairRdd/join/JoinOperations.java)     

Output File  |  
---------- | 
[out/age_address_join.text/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/age_address_join.text/part-00000)|
[out/age_address_left_out_join.text/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/age_address_left_out_join.text/part-00000)|
[out/age_address_right_out_join.text/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/age_address_right_out_join.text/part-00000)|
[out/age_address_full_out_join.text/part-00000](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/out/age_address_full_out_join.text/part-00000)

****

### C20 Accumulators    

1.  Stack Over Flow Survey Example

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.advanced.accumulator |[StackOverFlowSurvey.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/accumulator/StackOverFlowSurvey.java) |[in/2016-stack-overflow-survey-responses.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/2016-stack-overflow-survey-responses.csv)  

_**Output File**_     
```
Count of responses from Canada: 77
Total count of responses: 2000
Count of responses missing salary middle point: 566
```

1.  Stack Over Flow Survey FollowUp Example

Package |Main File  | Input File
---------- | ---------------------------------------------------------------------- | ------
com.jims6602.advanced.accumulator |[StackOverFlowSurveyFollowUp.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/accumulator/StackOverFlowSurveyFollowUp.java)| [in/2016-stack-overflow-survey-responses.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/2016-stack-overflow-survey-responses.csv) 

_**Output File**_     
```
Count of responses from Canada: 77
Number of bytes processed: 2360248
Total count of responses: 2000
Count of responses missing salary middle point: 566
```  
***

### C21 Broadcast Variables       

1.  United Kingdom Maker Spaces Example

Package |Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.advanced.broadcast | [UkMakerSpaces.java ](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/broadcast/UkMakerSpaces.java)    

Input File | Input File
---------- | ----------------------------------------------------------------------
[in/uk-makerspaces-identifiable-data.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/uk-makerspaces-identifiable-data.csv)|[in/uk-postcode.csv ](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/uk-postcode.csv)  

_**OUTPUT**_
```
Rhondda Cynon Taf : 1
Oxford : 2
Berkshire : 1
Canterbury : 1
Lancaster : 1
Swansea : 1
Tower Hamlets : 3
.
.
.
```
2. United Kingdom Maker Spaces Without Broadcast      

Package |Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.advanced.broadcast |[UkMakerSpacesWithoutBroadcast.java](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/broadcast/UkMakerSpacesWithoutBroadcast.java)    

Input File | Input File
---------- | ----------------------------------------------------------------------
[in/uk-makerspaces-identifiable-data.csv](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/uk-makerspaces-identifiable-data.csv) |[in/uk-postcode.csv ](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/in/uk-postcode.csv)  

_**OUTPUT**_
```
Oxford : 2
Carlisle : 1
Renfrewshire : 1
Berkshire : 1
Canterbury : 1
Lancaster : 3
Swansea : 1
Tower Hamlets : 4
.
.
.
```



   