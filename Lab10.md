# ASSIGNMENT - 10

I am training the system for three datasets i.e., **Tomato, grapes, watermelon** using the inception model. Inception model gives the higher accuracy than compared to normal image classification. The trained system is connected to google conversation api and web application.

**Tools Used**: Pycharm porfessional with python 3.5.2 using the anaconda virtalenv.

## Task1: 

**Retrain Inception Model final layer **:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/accuracy.JPG)

**Accuracy**: 97.8%

**Tensorboard Visualization for Training:**

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scalar_accuracy.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scalar_crossEntropy.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scalar_finalTraining.JPG)

**Sample Image Used for testing**:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/sampleImage.JPG)

**Scored Obtained**:

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scores.JPG)

**Tensorboard Visualization for Testing:**

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scalar_accuracy_validation.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scalar_crossEntropy_validation.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/retrain/scalar_finalTraining_validation.JPG)

## Task2:

We are using the tensorflow as front end for the web application. We need to use the above trained data in this program and call the index.html web page in the label_image.py. Here we are using the FLASK_CORE import to execute this.

**Command to initialize the app:**

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/web/initialize.JPG)


**LocalHost run URL generated:**

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/web/run.JPG)

**Observation:**As we have the accuracy is 97% we can observe that all images are predicted correctly.

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/web/p1.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/web/p2.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/web/p3.JPG)

In the below image only part of the predict is observed

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/screenshots/web/p4.JPG)

## Integrating with google conversation API

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/heroku.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/heroku_deploy.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/tomatoAPI.jpeg)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/tomato.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/grapes.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/sampleResponse.JPG)

![](https://github.com/sujithaPuthana/BigDataApps-Spring2016-LabAssignments/blob/master/Lab10/documentation/convAPI/watermelon.JPG)

## Source: [https://www.dropbox.com/home/BigData_Assi10_Source](https://www.dropbox.com/home/BigData_Assi10_Source)




