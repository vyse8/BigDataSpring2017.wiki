**1. Tensorflow Programming**

For this application, I leveraged the CNN python script that we had discussed in the previous lab.  By using this as a base, I adopted my own dataset consisting of houses in order to determine the accuracy and time. Here is an example image from the dataset that I used:
![Dataset Sample](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/1.jpg)

After running this application, I received the following results for the accuracy and time of the CNN model:
![CNN Output](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/CNNOutput.PNG)

After receiving the console output results, I went to Tensorboard in order to look at more details.  Upon viewing the graph in Tensorboard, the following image displayed representing the different tensors.
![Tensorboard Graph](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/Tensorboard%20Graph.PNG)

Also within Tensorboard, I was able to find many other graphs that depicted results from the logs.  Cross-entropy was another metric that I found interesting as seen below.
![Cross Entropy](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/Cross%20Entropy.PNG)

**2. VQA**

For this application, since it needed to be relevant to my own project, I decided to expand upon my Android application that uses web components and also the Clarifai API with additional VQA features.  My application, CVRT, allows the user to select any image from their phone's gallery, and to then ask questions about it via Google's Speech API. This will then pass the image to Clarifai to retrieve image recognition results and to then verbally provide an answer back to the user. 
The home page for this application is seen below:
![CVRT Home Page](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/CVRT%20Home%20Page.PNG)

Once an image is selected, the user then hits the 'Mic' button in order to ask a question. This changes the UI to display the following prompt:
![Google Speech API Integration](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/Google%20Speech%20API.PNG)

For example, with the combination of the Google Speech API, question detection, and the Clarifai API, the following result would be displayed to the user with the question of "What is in this picture?"
![CVRT Output](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%209/Documentation/Clarifai%20API.PNG)

All code can be found in the Source Folder and Screenshots are located within the Documentation Folder.