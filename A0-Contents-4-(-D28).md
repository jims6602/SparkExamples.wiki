# A0 Contents 4 ( D28 )    

Package |Main File 
---------- | ----------------------------------------------------------------------
com.jims6602.sparkSql | [RddDatasetConversion](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/sparkSql/RddDatasetConversion.java)

### Output    
```
=== Print out schema ===
root
 |-- ageMidPoint: integer (nullable = true)
 |-- country: string (nullable = true)
 |-- occupation: string (nullable = true)
 |-- salaryMidPoint: integer (nullable = true)

=== Print 20 records of responses table ===
+-----------+-----------+--------------------+--------------+
|ageMidPoint|    country|          occupation|salaryMidPoint|
+-----------+-----------+--------------------+--------------+
|         22|Afghanistan|                    |          null|
|         32|Afghanistan|Mobile developer ...|         45000|
|       null|Afghanistan|                    |          null|
|       null|Afghanistan|              DevOps|          5000|
|         65|Afghanistan|                    |          null|
|         22|Afghanistan|                    |          null|
|       null|Afghanistan|       Growth hacker|        210000|
|         27|Afghanistan|Back-end web deve...|          5000|
|         27|    Albania|                    |          null|
|         22|    Albania|Back-end web deve...|          5000|
|         27|    Albania|Full-stack web de...|          5000|
|         22|    Albania|Full-stack web de...|         15000|
|         27|    Albania|Full-stack web de...|          5000|
|         27|    Albania|Back-end web deve...|          5000|
|         22|    Albania|Back-end web deve...|         15000|
|         45|    Algeria|                    |          null|
|         27|    Algeria|   Desktop developer|          null|
|         16|    Algeria|             Student|          null|
|         22|    Algeria|                    |          null|
|         27|    Algeria|   Desktop developer|         15000|
+-----------+-----------+--------------------+--------------+
only showing top 20 rows

Response{country='Denmark', ageMidPoint=32, occupation='Mobile developer - iOS', salaryMidPoint=55000}
Response{country='Denmark', ageMidPoint=22, occupation='Analyst', salaryMidPoint=35000}
Response{country='Denmark', ageMidPoint=27, occupation='System administrator', salaryMidPoint=55000}
.
.
.
```