# Spark SQL join Vs. core Spark join

* Spark SQL supports the same basic join types as core Spark.

* Spark SQL Catalyst optimizer can do more of the heavy lifting for us to optimize the join performance.

* Using Spark SQL join, we have to give up some of our control. For example, Spark SQL can sometimes push
down or re-order operations to make the joins more efficient. The downside is that we do not have controls over the partitioner for Datasets, so we can not manually avoid shuffles as we did with core Spark joins.

# Spark SQL Join Types

* The standard SQL join types are supported by Spark SQL and can be specified as the joinType when performing a 
join.

```
public Dataset<Row> join(Dataset<?> right, Column joinExprs, String joinType)

makerSpaceDataset.join( postCodeDataset, col("postcode"), "left_ounter");
```

## Spark SQL join types:
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/inner_join.PNG" 
alt="inner_join" 
height="200px"/>  

- inner 

- outer 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/left_outer_joins.PNG" 
alt="left_outer_joins" 
height="200px"/> 

- left outer

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/right_outer_joins.PNG" 
alt="right_outer_joins" 
height="200px"/> 

- right outer

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/left_semi_joins.PNG" 
alt="left_semi_joins" 
height="200px"/> 

- left semi


# Join Problem   

* The postcode in the maker space RDD is the full postcode,
- W1T 3AC

* The postcode in the postcode dataset is only the prefix of the postcode.
- W1T

## Join condition:

* If the postcode column in the marker space data source starts with the postcode column in the postcode data source.

## Conner case:

* W14D T2Y might match both W14D and W14

## Solution:

* Append a space to the postcode prefix

* Then W14D T2Y only matches "W14D", not "W14" 
