**1. Spark Programming - Write a spark program for the following Machine Learning Task.**
**Create  your  own  dataset  for  Image  Classification  Problem.  Use  the  workflow  as  discussed  in  the Tutorial  4 Session  using  any  classification  algorithm  (e.g.,  Random  Forest,  Naïve  Bayes)  excluding Decision Tree. Report the accuracy and confusion matrix obtained. In the Wiki Page, include a brief description of your dataset and purpose behind image classification problem**

For this application, I used a similar structure as the previous lab, but modified the algorithm to leverage Random Forest instead of the Decision Tree algorithm. For my dataset, I decided to use three classes (cows, cheese, houses) as I wanted to maintain my plurality vs. singularity tests in regards to image classification.  This plurality variable allowed my image classification problem to answer new questions, as it allowed me to see the changing accuracy given the amount of the object in each image.  For this dataset, I used 50 images from each class to train the Random Forest model.  After the training was complete, I used 5 images from each class to test the model. 
![Random Forest Model](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Random%20Forest%20Model%20and%20Image%20Classes.PNG)

In the image above, my input data appears on the left, as well as part of the code used for the Random Forest Model. After running this application the model was built and the accuracy, as well as the confusion matrix were displayed as seen below: 
![Accuracy and Confusion Matrix](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Output/Accuracy%20and%20Confusion%20Matrix.PNG)

As you can see, the accuracy of the model was listed at 66% and the confusion matrix had a diagonal trend in regards to class attribution.

**2. Client Application using Spark API - Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.**

For this application I decided to leverage my idea of a word character count through a Spark API call.  This application would ask for a word to be provided as its input, and would then output the length of the word.  I started with the UI and came up with the following html page:
![Word Count UI](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Spark%20API%20UI.PNG)
Here is a segment of the html block for the above UI:
![HTML](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Spark%20API%20HTML.PNG)
Once the Submit button is clicked, the custom.js code would trigger which would then use AJAX to pass the parameters to my Spark server code. In order to launch this UI on my localhost, I used the superstatic command which allowed me to make dynamic changes to the interface.
![Superstatic](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Superstatic.PNG)
Once the UI was deployed and my Simple Server was running, typing "testing" into my application and clicking Submit yielded the following result:
![Word Count Output](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Output/Word%20Count.PNG)

**3. Google Conversion Actions API Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial.**

For this application, I used the API.AI site to create my own agent.  I then gave that agent the following intents as seen below:
![Intents](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Google%20Intents.PNG)
After integrating this with Google Actions, I was able to preview the agent.  Using the Web Simulator I achieved the following test dialog:
![Dialog 1](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Output/Google%20Dialog%201.png)
![Dialog 2](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%205/Documentation/Output/Google%20Dialog%202.png)

I was able to confirm that the behavior and the response results are the same when tested against an actual Google Home Device

All source code and input/output data can be found in the Lab 5 Source and Documentation folders.
