## Dataset
A dataset is basically a collection of data; it can be a list of strings, a list of integers or even a number of rows in a relational database.     

## Resilient Distributed Datasets (RDD)   
* RDDs can contain any types of objects, including user-defined classes.     

* An RDD is simply a compilation around a very large dataset. In Spark, all work is expressed as either creating new RRDs, transforming existing RDDs, or calling operations on RDDs to compute a result.    

* Under the hood, Spark will automatically distribute the data contained in RDDs across your cluster and parallelize the operations you perform on them.   

* Most of you might be knowing the full form of RDD, it is Resilient Distributed Datasets. Resilient because RDDs are immutable(can't be modified once created) and fault tolerant, Distributed because it is distributed across cluster and Dataset because it holds data.          

## What can do we do with RDDs?     
### 1. Transformations    
* Apply some functions to the data in RDD to create a new RDD. Transformations return RDDs.


* One of the most common transformations is a **filter** which will return a new RDD with a subset of the data in the original RDD.    

_**Example**_   
Will return just string that will contain the letters "an". For examples "ab**an**dons" or "aberr**an**t"
```
JavaRDD<String> lines = sc.text(in/uppercase.text");
JavaRDD<String> linesWithFriday = line.filter(line -> line.contains("an");
```

### 2. Actions     
* Compute a result based on an RDD. Actions return some other data type.   

* One of the most popular Actions in **first**, which returns the first element in an RDD.       
 
_**Example**_  
```
JavaRDD<String> lines = sc.text(in/uppercase.text");
String firstLine = lines.first();
```
## Spark RDD general workflow        
* Generate initial RDD's form external data.   

* Apply transformations.    

* Launch actions.   

## Lazy Evaluation    

* Transformations on RDDs are lazily evaluated, meaning that Spark will not begin to execute until it sees action.   

* Rather than thinking if an RDD as containing specific data, it might be better to think of each RDD as consisting of instructions on to compute the data that we build up through transformations.  

* Spark uses lazy evaluation to reduce the number of passes it has to take over our data by grouping operations together. 



