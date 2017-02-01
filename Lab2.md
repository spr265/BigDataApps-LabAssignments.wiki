Assignment 2: Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions. 

## Transactions :

**1. Union :**	Return a new dataset that contains the union of the elements in the source dataset and the argument.

**2. Intersection :** Return a new RDD that contains the intersection of elements in the source dataset and the argument.

**3. Distinct :** 	Return a new dataset that contains the distinct elements of the source dataset.

## Actions :

**1. saveAsTextFile :** Write the elements of the dataset as a text file (or set of text files) in a given directory in the local filesystem, HDFS or any other Hadoop-supported file system. Spark will call toString on each element to convert it to a line of text in the file.
**2. count:** Return the number of elements in the dataset.

Screen Shot:

 1. Input File 1:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/input1.PNG)

 2. Input File 2:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/input2.PNG)

 3. Program : 

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/program.PNG)

 4. Union Output : 

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/union_output.PNG)

 5. Intersection Output : 

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/intersection_output.PNG)

 6. Distinct Output : 

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/distinct_output.PNG)

### Word Count: 

Considering the input file 1 as input:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab2/documentation/screenshots/MAPREDUCE.PNG)


Bibilography:

1. http://spark.apache.org/docs/latest/programming-guide.html 
2. Class tutorial
