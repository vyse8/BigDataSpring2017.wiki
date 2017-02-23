**1. Spark Programming - Write a spark program for the following Machine Learning Task.**
**Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained. In the Wiki Page, include a brief description of your dataset and purpose behind image classification problem**

For this application, I used a similar structure as the previous lab, but modified the algorithm to leverage Random Forest instead of the Decision Tree algorithm. For my dataset, I decided to use three classes (cows, cheese, houses) as I wanted to maintain my plurality vs. singularity tests in regards to image classification.  This plurality variable allowed my image classification problem to answer new questions, as it allowed me to see the changing accuracy given the amount of the object in each image.  For this dataset, I used 50 images from each class to train the Random Forest model.  After the training was complete, I used 5 images from each class to test the model. 
![Random Forest Model](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Random%20Forest%20Model%20and%20Image%20Classes.PNG)

In the image above, my input data appears on the left, as well as part of the code used for the Random Forest Model. After running this application the model was built and the accuracy, as well as the confusion matrix were displayed as seen below: 
![Accuracy and Confusion Matrix](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Output/Accuracy%20and%20Confusion%20Matrix.PNG)

As you can see, the accuracy of the model was listed at 66% and the confusion matrix had a diagonal trend in regards to class attribution.

**2. Client Application using Spark API - Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.**


