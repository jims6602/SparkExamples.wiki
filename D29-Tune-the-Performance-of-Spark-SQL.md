# Tune the Performance of Spark SQL      

## Built-in Optimization     
* Spark SQL has some built-in optimizations such as predicate push-down which allows Spark SQL to move some parts of our query down to the engine to the engine we are querying.     

## Caching    
* If you find performing some queries or transformations on a dataset repeatedly, we should consider caching the dataset which can be done by calling the cache method on the dataset.

```
responseDataset.cache();
```
* When caching a dataset, Spark SQL uses an in-memory columnar storage for the dataset.

* If our subsequent queries depend only on subsets of the data, Spark SQL will minimize the data read, and automatically tune compression to reduce garbage collection pressure and memory usage.    

## Configure Spark Properties     

```
SparkSession session = SparkSession.builder()
        .config("CONFIG_KEY", "CONFIG_VALUE")
        .config("spark.sql.codegen", false)
        .getOrCreate();
```    
## Configure Spark Properties    

### **spark.sql.codegen**    

```
SparkSession session = SparkSession.builder()
        .config("spark.sql.codegen", false)
        .getOrCreate();
```

* It will ask Spark SQL to compile each query to Java byte code before executing it.    

* This **codegen** option could make long queries or repeated queries substantially faster, as Spark generates specific code to run them.    

* For short queries or some non-repeated as-hoc queries, this option could add unnecessary overhead as Spark has to run a compiler for each query. 

* It's recommended to use **codegen** option for workflows which involve large queries, or with the same repeated query.  

### spark.sql.inMemoryColumnarStorage.batchSize   

```
SparkSession session = SparkSession.builder()
        .config("spark.sql.inMemoryColumnarStorage.batchSize", 10000)
        .getOrCreate();
``` 

* When caching dataset, Spark groups together the records in batches of the size given by this option and compresses each batch.   

* The default batch size is 1000.  

* Having a large batch size can improve memory utilization and compression.    

* A batch with a large number of records might be hard to build up in memory and can lead to an **OutOfMemoryError**.








