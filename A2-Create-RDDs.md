## How to create an RDD   
### 1. Parallelize     

* Take an existing collection in your program and pass it to SparkContext's **parallelize** method.    

```
List<Integer> inputIntegers = Arrays.asList( 1, 2, 3, 4, 5);
JavaRDD<Integer> integerRdd = sc.parallelize(inputIntegers);
```  
* All the elements in the collection will then be copied to form a distributed dataset that can be operated on in parallel.

* Very Hardy to create an RDD with little effect.    

* NOT practical working with large datasets.   

### 2. Load from External Storage     

* Load RDDs from external storage by calling **textFile** method on Sparkcontext.          
     
```
JavaSparkContext sc = new JavaSparkContext(conf);
JavaRDD<String> lines = sc.textFile( in/uppercase.text");
```    

* The external storage is usually a distributed file system such as Amazon S3 or HDFS.   

* There are other data sources which can be integrated with Spark and used to create RDDs including JDBC, Cassandra, and Elastisearch, etc.     

## Drivers and Connector    

* [Spark JDBC driver](https://docs.databricks.com/spark/latest/data-sources/sql-databases.html)

* [Spark Cassandra connector](http://www.datastax.com/dev/blog/kindling-an-introduction-to-spark-with-cassandra-part-1)

* [Spark Elasticsearch connector](https://www.elastic.co/guide/en/elasticsearch/hadoop/current/spark.html)