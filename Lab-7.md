**TensorFlow Programming: Write a TensorFlow program for the following Task. a.Implement linear regression for dataset that is not covered in class (e.g. Boston Dataset -https://archive.ics.uci.edu/ml/datasets/Housing).b.Plot training cost using Matplotlib in python. c.Implement cross-validation (Optional)**

For this application, I used the following Boston dataset for my input:
![Boston Dataset](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%207/Documentation/Dataset.PNG)

As a result, the first thing done in this code was to read the data in from the set and assign it accordingly. This was done in the following blocks of code:
![Input Read](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%207/Documentation/Top%20Source%20Code.PNG)

By leveraging the information given in class, I was able to use the following code to compute and then output the appropriate results. This uses the power of tensorflow and the advantages of sessions in order to perform the linear regression.
![Source Code](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%207/Documentation/Source%20Code%202.PNG)

When ran, this application produces the following output showing the MSE and the training cost:
![Training Cost](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%207/Documentation/Training%20Cost.PNG)

Using the matplotlib, I then also output the Linear Regression model once the MSE and training cost have been determined.
![Linear Regression Plot](https://github.com/vyse8/BigDataSpring2017/blob/master/Lab%207/Documentation/Plot.PNG)

All code can be found in the Source Folder and Screenshots are located within the Documentation Folder.