                                          

## **Task1**

###  Image  Classification  Problem:

### Data Set

The dataset considered are the fruits i.e., apple, banana, grapes, guava, orange, pineapple. This dataset is used for classfication of fruits and teaching kids in identifying the fruits. It can be used in education domain. Training the system can also cluster the bunch of fruits.

Classification is performed with accuracy of 82% as the data is collected in a way that all types of data are covered. All classification of fruits i.e., all types w.r.t colors and breeds are covered in input.

### Accuracy : 0.8235294117647058

### Confusion Matrix :

3.0  0.0  0.0  0.0  0.0  0.0

0.0  2.0  1.0  0.0  0.0  0.0

0.0  0.0  3.0  0.0  0.0  0.0

0.0  1.0  0.0  1.0  0.0  0.0

0.0  1.0  0.0  0.0  2.0  0.0

0.0 0.0 0.0 0.0 0.0 3.0

### Input:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/dataset.PNG)

### Accuracy and Confisuion Matrix:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/accuracy.PNG)

Output : 

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/histogram_output.PNG)


## **Task2** : Testing the trainind data 

Using the above obtained models to test.

**Correct Prediction:**

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/apple_test.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/grapes_test.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/orange_test.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/pineapple_test.PNG)

**Wrong Prediction**

As the acciracy was only 82% , we can observe the data is predicted wrong.

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/wrong1_test.PNG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/wrong2_test.PNG)

As the images are not clear we can observe that they are not predicted correct.


## **Task3**

Google Conversion Actions API:

Deploying the application to heroku

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/heroku.PNG)

Checking the webhook url:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/webhook.PNG)

Enabling in api.in

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/webhook_enable.PNG)

Creating the intents:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/intents_googleAPI.PNG)

Conversation using the google simulator:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab5/documentation/screenshots/simualtor_respose_googleAPI.PNG)

