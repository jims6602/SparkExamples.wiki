## Map and Filter Transformation    

* Transformations are operations on RDDs which will return a **new** RDD.    

* The two most common transformations are **filter** and **map**. 

## filter() transformation    

* Takes in a function and returns an RDD formed by selecting those elements which pass the filter function. 

* Can be used to remove some invalid rows to clean up the input RDD or just get a subset of the input RDD based on the filter function.     

```
JavaRDD<String> cleanedLines = lines.filter( line -> !line.isEmpty() );
```

## map() transformation    

* Takes in a function and passes each element in the input RDD through the function, with the result of the function being the new value of each element in the resulting RDD.   

* It can be used to make HTTP requests to each URL in our input RDD, or it can be used to calculate the square root of each number.   

```
JavaRDD<String> URLs = sc.textFile( "in/urls.text" );
URLs.map( url -> makeHttpRequest( url ) );
```

* The return type of the map function is not necessarily the same as its input type.

```
JavaRDD<String> lines = sc.textFile( "in/uppercase.text" );
JavaRDD<Integer> lengths = lines.map( line -> line.length() );
```
