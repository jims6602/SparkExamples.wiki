# Dataset and DataFrame    

* A dataset is a strong types collection of domain-specific objects can be transformed in parallel using functional 
or relational operations.

* Each Dataset also has an untyped view called a DataFrame, which is a Dataset of Row.

```
Dataset<Row> = DataFrame
```

# Row   

* Row objects represent records inside dataset and are simply fixed-length arrays of fields.

* Row objects have a number of getter functions to obtain the value of each field given its index.
The get method takes a column number and returns us an object type; we are responsible for casting
the object to the correct type.

```
Object field7 = row.get(7);
```

* For primitive and boxed types, there is a get type method, which returns the value of that type.

```
long field1 = row.getLong(1);
boolean field2 = row.getBoolean(2);
```

# Encoders

* Dataset API has the concept of encoders which translate between JVM representations which are Java object and
Spark's internal binary format.

* Spark has built-in encoders such as integer encoder or long encoder which are very advanced in that they generate
bytecode to interact with off-heap data and provide on-demand access to individual attributes without having to deserialize an entire object.

```
Encoders.INT();
Encoders.LONG();
```

# Encoders   

* When we call encoders bean method on the response object, it creates an encoder for Java Bean of type Response.

```
Encoder<Response> responseEncoder = Encoders.bean(Response.class);
```

* The encoder is used to convert a JVM object of the type response to and from the internal Spark SQL representation.

* Supported field types:
- all primitive types (int, long, etc.)
- all boxed types (Integer, Long, etc.)
- list and arrays

* Not supported field types:
- optional fields and map

* The class must have a constructor with zero arguments and all the fields have a setter method.
