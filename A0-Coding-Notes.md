## Coding Notes

### Cores 
A core is a basic computation unit of CPU and a CPU may have one or more cores to perform tasks at a given time. The more cores we have, the more work we can do. In spark, this controls the number of parallel tasks an executor can run.

local[2] : 2 cores    
local[*] : all available cores    
local    : 1 core     

```
SparkConf conf = new SparkConf().setAppName("airports").setmain("local[2]");
````
## Passing functions to Spark  

In Java functions can be passed as Anonymous Inner Class, Named Class, or in Java 8 as Lambda expressions.    

When using Anonymous Inner Class or Named Class the interfaces can be found in the following package org->apache->spark->api->java in the Spark JAR files.      

Example  

This fuction has one input and one output.      

```
package org.apache.spark.api.java.fuction;

import java.io.serializable;

/**
* Base interface for functions whose return types do not create 
* special RDDs. PairFunction and DoubleFunction are handled separately, 
* to allow PairRDDs and DoubleRDDs to be constructed when mapping RDDs 
* of other types.
*/

public interface Function<T1, R> extends Sericalizable {
 R call(T1 v1) throws Exception;
}
```

## Using functions in Spark    

Example ( Anonymous Inner Class )

```
public class Uppercase {
	public static void main(String[] args) throws Exception {

		SparkConf conf = new Sparkconf()
                                       .setAppName("uppercase")
                                               .setmain("local[*]");

		JavaSparkContext sc = new JavaSparkContext(conf);
		JavaRDD<String> lines = sc.textFile(  "in/uppercase.text" );

		lines.filter( new Function<String, Boolean>() {
			@Override
			public Boolean call( String line ) throws Exception {
				return line.startsWit("Friday");
                        }
                });

        }
}

```
 
Example ( Named Class )

```
public class Uppercase {
	public static void main(String[] args) throws Exception {

		SparkConf conf = new Sparkconf()
                                       .setAppName("uppercase")
                                            .setmain("local[*]");

		JavaSparkContext sc = new JavaSparkContext(conf);
		JavaRDD<String> lines = sc.textFile(  "in/uppercase.text" );

		lines.filter( new StartsWithFriday() );

        }
	static class StartsWithFriday implements Function<String, Boolean>{
		public Boolean call ( String line ){
		   return line.startsWith("Friday");
		}
        }
}

```

Example ( Lambda Expression )

```
public class Uppercase {
	public static void main(String[] args) throws Exception {

		SparkConf conf = new Sparkconf()
                                        .setAppName("uppercase")
                                              .setmain("local[*]");

		JavaSparkContext sc = new JavaSparkContext(conf);
		JavaRDD<String> lines = sc.textFile(  "in/uppercase.text" );

		lines.filter( line -> line.startWith("Friday") );

        }

}

```

# References
* [Lambda Expressions - Oracle](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
* [Lambda Expressions - Java World](http://www.javaworld.com/article/2092260/java-se/java-programming-with-lambda-expressions.html)