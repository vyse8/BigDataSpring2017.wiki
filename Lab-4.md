**1. Spark Programming:  **
**Write a spark program for the following Machine Learning Tasks.  **
**Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using Decision Tree Algorithm. Report the accuracy and confusion matrix obtained.**
**In the Wiki Page, include a brief description of your dataset and purpose behind image classification problem**

For the spark program above, I used three classes to solve my image classification problem.  These classes were cheese, cows, and houses. I chose these objects since they can all be pluralized in most pictures, and I wanted to test the effectiveness of image classification with both singular versions and plural versions of each class present in the dataset. 
![Cow](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%204/Documentation/Input/test/cows/3.jpg) <br></br>
For the training set of data I used 50 images from each class, for a total of 150 images, to train my Decision Tree model. I then used 5 images in each class for the test data. 
![Decision Tree and Classes](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%204/Documentation/Decision%20Tree%20and%20Classes.PNG) 
In the image above, you can see some of the input data on the left, as well as the code block for the Decision Tree Model. I gave this model a depth of 5 as its max, and 32 as its max bin size.  After running this application the model was built and the accuracy, as well as the confusion matrix were displayed as seen below:
![Confusion Matrix and Accuracy](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%204/Documentation/Confusion%20Matrix%20and%20Accuracy.PNG)
As you can see, the accuracy of the model was listed at 66% and the confusion matrix had an appropriate diagonal trend in regards to class attribution.   

**2. Google Conversion API (Optional: Bonus Points)**

**Build a simple application to have a conversion about the summary you had generated about your video in Lab Assignment 3 Video Annotation. **

For this application, I used the API.AI site to create my own agent.  I then gave that agent the following intents as seen below:
![Intents](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%204/Documentation/Google%20Intents.PNG)
After integrating this with Google Actions, I was able to preview the agent.  Using the Web Simulator I achieved the following test dialog:
![Dialog 1](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%204/Documentation/Google%20Dialog%201.png)
![Dialog 2](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%204/Documentation/Google%20Dialog%202.png)

All source code and input/output data can be in the Lab 4 Source and Documentation folders.
