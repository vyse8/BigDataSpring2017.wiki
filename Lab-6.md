**1.	Spark Programming:  **
**Write a spark program for the following Machine Learning Task.  **
**Create your own dataset for Image Classification/Object Detection Problem. Handle fuzzy classification/object detection task using at least two classification algorithms (e.g., Decision Tree, Random Forest, Naïve Bayes). Report the accuracy and confusion matrix obtained.**
**In the Wiki Page, include a brief description of your dataset and your approach and results for image classification **

For this application I split each executable into a separate classification algorithm.  I decided to use Decision Tree for the first one as seen here:
![Decision Tree](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Decision%20Tree.PNG)

My dataset consisted of an image of cheese, a cow, and a house.  After performing the feature extraction seen below, I was able to pass these values into the classification algorithms.
![Feature Extraction](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Feature%20Extraction.PNG)

The decision tree algorithm provided me with the following results for accuracy and it's associated confusion matrix:
![Accuracy and Confusion Matrix]
(https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Decision%20Tree%20Accuracy%20and%20Confusion%20Matrix.PNG)

After the decision tree algorithm completed, I turned my attention to the Random Forest classification algorithm.  This was structured as follows:
![Random Forest](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Random%20Forest.PNG)

After running my dataset through the Random Forest model, it returned the following accuracy and confusion matrix:
![Accuracy and Confusion Matrix](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Random%20Forest%20Accuracy%20and%20Confusion%20Matrix.PNG)

**2.	Android Application using Spark API/Clarifei API**
**Write an Android application **
**1)	Image classification (fuzzy) and object detection through the Spark API  **
**2)	Image classification/object detection using Clarifei API https://www.clarifai.com/api**
**Refer to Tutorial 6 for fuzzy image classification/object detection**
**Refer to Tutorial 5 Spark API tutorial.**
**Refer to Tutorial 3 Clarifei API tutorial.**

For the Android application, I decided to create an app that would allow for scrolling through a set of images, and then having a button that would pass the new image for image analysis.  This resulted in the following UI:
![Android UI](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Android%20App%20UI.PNG)

The background image is dynamic and changes upon pressing the 'Skip Button'.  The Image Analysis component is also called once the Skip Button is pressed for the newly displayed picture.  Here is what the function looks like for my Clarifai API call:
![Clarifai Android Code Block](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Android%20Clarifai%20Code%20Block.PNG)

And here is similar image analysis done via fuzzy:
![Fuzzy Prediction](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Fuzzy%20Prediction%20Android.PNG)

In order to verify that my algorithm was working appropriately, I wrote the image analysis results to the console line and confirmed that it is in accordance with the background image.
![Android Output](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%206/Documentation/Output.PNG)

As you can see, the image analysis results are consistent with the background image as you can tell that the labels furniture, room, home, seat etc. are all accurate.  Once the method is called, I wipe the associated arrays so that when the button is pressed again, new image analysis results are generated that correspond with the newly displayed background.

All code can be found in the Source Folder and Screenshots are located within the Documentation Folder.