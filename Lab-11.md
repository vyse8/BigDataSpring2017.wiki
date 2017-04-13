**1. Tensorflow Programming**

For this application, I leveraged some of the existing code that we had covered in the lab, and then attempted to expand upon it with my own dataset.  Once again I chose to use the housing dataset that I have used in prior labs. Here is an image from that dataset: <br></br>
![Dataset Example](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2010/Documentation/1.jpg)

While I was able to generate some captions, I was not receiving accurate results pertaining to houses. Perhaps my dataset required further formatting as it consistently mistook my houses for tents, cars, and even a castle in one instance. 

**2. Q & A**

For this application, since it needed to be relevant to my own project, I continued to expand upon my Android application that uses web components as well as include pieces that would reference the Tensorflow API. My application, CVRT, allows the user to select any image from their phone's gallery, and to then ask questions about it via Google's Speech API. After this is done, the image is passed off for image analysis.

The main title screen appears as below:
![CVRT Home Page](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2011/Documentation/CVRT%20Home%20Page.PNG)

In this workflow, after the user selects an image, the user can select a button to ask a question. This will be reflected in the UI via this prompt:
![Google Speech API](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2011/Documentation/Google%20Speech%20API.PNG)

For example, with the combination of the Google Speech API, question detection, and image analysis, the following result would be displayed to the user with the question of "What is in this picture?"
![Results](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%2011/Documentation/Calling%20the%20API.PNG)

In order to expand upon the features of the Q & A for this lab, I also added metrics to CVRT.  This allows for the user to click in the top-right of the UI to pull up the Metrics menu.  This menu has a spinner which allows for the display of various Q & A Results (i.e.  Questions asked per date, correct answers given, question type per date etc.).  This is powerful as it allows for us to track trending data, both with the model and the patient using the application. The Speech Synthesis Engine is also still in place to provide a natural verbal response back to the user which is an expansion of the concepts presented in the demo.

All code can be found in the Source Folder and Screenshots are located within the Documentation Folder.