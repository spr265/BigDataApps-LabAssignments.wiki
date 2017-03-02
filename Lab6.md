                                             ## **Assignment 6**

##Task 1:

Create   your   own   dataset   for   Image   Classification/Object   Detection   Problem.   Handle   fuzzy classification/object  detection  task  using  at  least  two  classification  algorithms  (e.g.,  Decision  Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.

**Feature Extraction**

Extracting the features.txt and testfeatures.txt to be used for fuzzt model by usisng the Feature Extraction.

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/featureExtraction.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/featureExtraction2.PNG)


**Decision Tree:**

### Accuracy: 33%

The accuracy is very less, so the system is not trained well. Only the second image is acccurate.

### Confusion Matrix:

0.0 1.0 0.0
0.0 1.0 0.0
0.0 1.0 0.0

### Output:

Desicion Tree

Accuracy:0.3333333333333333

Precision:0.0

FMeasure:0.0

Recall:0.0

Confusion Matrix:

0.0  1.0  0.0  
0.0  1.0  0.0  
0.0  1.0  0.0  

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/DT1.PNG)

**Random Forest**

### Accuracy: 33%

The accuracy is very less, so the system is not trained well. Only the second image is accurate.

### Confusion Matrix:
0.0 1.0 0.0
0.0 1.0 0.0
0.0 1.0 0.0

### Output:

Random Forest

Accuracy:0.3333333333333333

Precision:0.0

FMeasure:0.0

Recall:0.0

Confusion Matrix:

0.0  1.0  0.0  
0.0  1.0  0.0  
0.0  1.0  0.0  

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/RF1.PNG)


## Task 2

Write an Android application  
1)Image classification (fuzzy) and object detection through the Spark API  
2)Image classification/object detection using Clarifei API https://www.clarifai.com/api 

Running the Android application for object detection in android.

Step 1: Running the server

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/serverStarted.PNG)

Step 2: Launching the application on android device.

Step 3: Running the application to test the output.

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/onClick.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/fuzzy1.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/fuzzy2.PNG)

## Clarifai Android Application

Step 1: Launch the application
Step 2: Select the image to fetch the tags using clarifai API.

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/clarifai1.jpg)


![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab6/documentation/screenshot/clarifai1.jpg)