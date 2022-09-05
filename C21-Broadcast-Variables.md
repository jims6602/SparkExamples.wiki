## Broadcast Variables

* Broadcast variables allow the programmer to keep a read-only variable cached on each machine rather than shipping a copy of it with tasks.

* They can be used, for example, to give every node, a copy of a large input dataset, in an efficient manner.

* All broadcast variables will be kept at all the worker nodes for use in one or more Spark operations.

### Exercise     

* How are those marker spaces distributed across different regions in the UK?

#### UK Postcode 

* The postcode in the *maker space* RDD is the *full postcode*,
- W1T 3AC
- E14 9TC
- SW12 7YC

* The postcode in the *postcode* dataset is only the *prefix of the postcode*.
- W1T 
- E14 
- SW12

* [UkMakerSpaces Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/broadcast/UkMakerSpaces.java)    

* [UkMakerSpacesWithoutBroadcast Coding Example](https://github.com/jims6602/SparkExamples/blob/main/BasicTutorial/src/com/jims6602/advanced/broadcast/UkMakerSpacesWithoutBroadcast.java)  

### Procedures of using Broadcast Variables

*Create a Broadcast variable T by calling SparkContext.broadcast() on an object of type T.
- The broadcast variable can be any type as long it's serializable because of the broadcast needs to pass from the driver program to all the worker in the 
Spark cluster across the wore.
- You can also broadcast a custom Java object, just make sure the object implements the serializable interface.

* The variable will be sent to each node only once and should be treated as read-only, meaning updates will not be propagated to other nodes.

* The value of the broadcast can be accessed by calling the value method in each node.

### Problems if Not using broadcast variables

* Spark automatically sends all variables referenced in our closures to the worker nodes. While this is convenient, it can also be inefficient because of the default task launching mechanism for small task sizes.

* We can potentially use the same variable in multiple parallel operations, but Spark will send it separately for each operation. 
- This can lead to some performance issue if the size of data to transfer is significant.
- If we use the same postcode map later, the same postcode map would be sent again to each node. 

