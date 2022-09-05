# Dataset    

* Datasets are the new hotness.   

* MLlib is on a shift to Dataset based API.

* Spark streaming which is heavily based on Dataset API

### Are RDDs being treated as second class citizens? No
### Are they being deprecated? No

* The RDDs are still the core and fundamental building block
of Spark.

* Both DataFrames and Datasets are built on top of RDDs.

## When to choose Dataset or RDD?

### RDD   

* RDD is the primary user-facing API is Spark.

* At the core, RDD is an immutable distributed collection of elements of your data, partitioned across nodes in your cluster that can be operated in parallel with low-level API that offers transformations and actions. 

* Using RDDs when:
- Low-level transformation, actions, and control of our dataset are needed.
- Unstructured data, such as media streams or streams of text.
_ Need to manipulate our data with functional programming constructs that domain
specific expressions. 
- Optimization and performance benefits available with Datasets are NOT needed. 

### Use Datasets when   
* Rich semantics, high-level abstractions, and domain-specific APIs are needed. 

* Our processing requires aggregation, averages, sum, SQL queries and columnar 
access on semi-structured data.  

* We want a higher degree of type-safety at compile time, typed JVM objects, and the benefit
of Catalyst optimization.

* Unification and simplification of APIs across Spark Libraries are needed. 

## In summary

* Consider using Datasets over RDDs, if possible.

* RDD will remain to be one of the most critical core components of Spark, and it is the underlying
building block for Dataset. 
