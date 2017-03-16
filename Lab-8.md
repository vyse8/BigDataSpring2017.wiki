**Write a TensorFlow program for the following Task.**
For this application I started by using my cow dataset that I had used in previous labs. 
![Dataset Sample](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/ImageDataSample.jpg)

Once this was converted, I had the following data to feed into my training/testing network:
![Input Data](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/TF%20Image%20Data.PNG)

A snippet of the algorithms used for the TensorFlow application were as follows:
![TensorFlow Code Snippet](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/TF%20Sample%20Code.PNG) 

I then ran the executable leveraging my dataset and received the following output in the console window:
![TensorFlow Output](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/TensorFlow%20Output.PNG)

After doing so, I tried for many hours to see the TensorBoard, however I continuously received the missing module BaseHTTPServer error.  Upon research via Google, I found that this occurs often for people in python 3 and is tied to certain releases of TensorFlow. Because of this limitation, I went and watched an hour of TensorBoard instructional videos so that I was aware of some of it's functionality/UI. 

**Develop a Cardboard App that is relevant to your own project: 360 Video Viewer with an additional feature**
For this application I decided to incorporate a feature that is tied to my semester project.  I went ahead and replaced the Volume Mute functionality from the Video Viewer sample, with a Clarifai feature that would send one of the main frames for image analysis. This repurposed UI looked as follows on my Samsung S7 Edge:
![Cardboard UI](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/Screenshot_20170315-172906.png)

Once the new button is clicked, I call my ClassifyImage function.  This function is responsible for pulling in the associated resource and assigning it to a Bitmap.
![Classify Image Function](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/ClassifyImageFunction.PNG)

This function then calls the CallClarifaiTask which builds all of the required network components for the Clarifai API call, and also launches the overall task to be performed in the background. 
![Clarifai Call](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/ClarifaiCall.PNG)

I then have the output from the clarifai call write to the console window which appears as follows:
![Output](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%208/Documentation/Output.PNG)

All code can be found in the Source Folder and Screenshots are located within the Documentation Folder.
