* Accumulators are variables that are used for aggregating information across the executors. For example, we can calculate how many records are corrupted or count events that occur during job execution for debugging purposes.       
 
### Exercise       
Questions we want to answer             

* How many records do we have in this survey result?         
* How many records are missing the salary middle point?       
* How many records are from Canada?       

* [StackOverFlowSurvey Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/accumulator/StackOverFlowSurvey.java)   

### Accumulators 

* Tasks on worker nodes cannot access the accumulator's value. 

* Accumulators are write-only variables.

* This allows accumulators to be implemented efficiently, without having to communicate every update. 

### Alternative to Accumulators

* Using accumulator is not the only solution to solve this problem.

* It is possible to aggregate values from an entire RDD back to the driver program using actions like *reduce* or *reduceByKey*. 

* But sometimes we prefer a simple way to aggregate values that, in the process of transforming an RDD, are generated at a different scale or granularity than that of the RDD itself. 

### Different Accumulator Types   

* Out of the box, Spark supports several accumulators of types such as Double and Long.

* Spark also allows users to define custom accumulator types and custom aggregation operations such as finding the maximum of the accumulated values instead of adding them.

* You will need to extend the AccumulatorV2 abstract class to define your custom accumulators.

### Exercise  

* Besides the *total* and *missingSalaryMidPoint* accumulators, add another accumulator to calculate the number of bytes processed. 

* [StackOverFlowSurveyFollowUp Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/accumulator/StackOverFlowSurveyFollowUp.java)   

