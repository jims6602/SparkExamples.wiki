##  Run Spark Application on Amazon EMR (Elastic MapReduce) cluster    

* Amazon EMR cluster provides a managed Hadoop framework that makes it easy, fast, and cost-effective to process vast amounts of data across dynamically scalable Amazon EC2 instances. 

* We can also run other popular distributed frameworks such as Apache Spark and HBase in Amazon EMR, and interact with data in other AWS data stores such as Amazon S3 and Amazon DynamoDb. 

## S3(Amazon Simple Storage Service)   

* We are going run our Spark application on top of the Hadoop cluster, and we will put the input data source into the S3. 

* S3 is a distributed storage system and AWS's equivalent to HDFS.    

* We want to make sure that    
     * Our date is coming from some distributed File system that can be accessed by every node on our Spark cluster.         
     * Our Spark application doesn't assume that our input data sits somewhere on our local disk because that will not scale.     

* By saving our input data source into S3, each spark node deployed on the ENR cluster can read the input data source from S3.       

[Spark on Amazon](https://github.com/jims6602/SparkExamples/blob/main/Documentation/Spark%20on%20Amazon.docx)     