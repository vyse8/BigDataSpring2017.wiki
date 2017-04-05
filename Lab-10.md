**1. Tensorflow Programming**

For this application, I leveraged the retrain python script that we had discussed in last week's lab.  Once I started to use this as my foundation, I adopted my own dataset that I've used in the past consisting of houses in order to determine the accuracy and time. Here is a house from that dataset: <br></br>
![Dataset Example](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/1.jpg)

After executing retrain.py, I received the following results for the accuracy of the Inception module:
![Accuracy](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/output%20accuracy.PNG)

After reviewing the accuracy of the module, I navigated to Tensorboard so that I could see the generated graphs.  The tensor graph appeared as follows:
![Tensorboard Graph](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/tensorboardGraph.PNG)

Other graphs in Tensorboard, such as cross-entropy or weights rendered as follows:
![Tensorboard Metrics](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/TensorboardWeightsCrossEntropy.PNG)

**2. VQA**

For this application, since it needed to be relevant to my own project, I continued to expand upon my Android application that uses web components as well as include pieces that would reference the Tensorflow API.  This was difficult as there are a few variations on how to install Tensorflow for Android use, albeit rare. I ended up attempting a similar approach to the following github implementation: https://github.com/tensorflow/tensorflow/tree/master/tensorflow/examples/android. My application, CVRT, allows the user to select any image from their phone's gallery, and to then ask questions about it via Google's Speech API. After this is done, the image is passed off for image analysis.

The main title screen now appears as below:
![CVRT Home Page](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/CVRT%20Home%20Page.PNG)

In this workflow, after the user selects an image, the user can select a button to ask a question. This will be reflected in the UI via this prompt:
![Google Speech API](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/Google%20Speech%20API.PNG)

For example, with the combination of the Google Speech API, question detection, and image analysis, the following result would be displayed to the user with the question of "What is in this picture?"
![Results](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/Calling%20the%20API.PNG)

All code can be found in the Source Folder and Screenshots are located within the Documentation Folder.