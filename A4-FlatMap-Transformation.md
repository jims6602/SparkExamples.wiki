# Flat Map Transformation    

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/SparkExamples/flat-map.PNG" 
alt="Flat Map" 
height="400px"/> 

## Flat-Mapping 
Flat-Mapping is transforming each RDD element using a function that could return multiple elements to new RDD. The simple example would be applying a flatMap to Strings and using the split function to return words to new RDD. The difference between flatMap and map is that for map transformation each input has one output. For flatMap, each input can have many outputs.

```
/**
* A function that return zero or more output records from input record.
*/
public interface FlatMapFuction<T,R> extends Serializable{
Iterator<R>  call(T t) throws Exception;
}
```