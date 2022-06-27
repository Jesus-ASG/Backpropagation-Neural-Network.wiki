# Backpropagation Neural Network
## Description
This is a neural network made with python, this .py file is fully writen in python and only python

## Instalation
Just download the file "Neural-Network.py" and add it into your project folder<br>
In this case there are two examples to show how to use it <br>
![image](https://user-images.githubusercontent.com/106128245/175854025-23961071-a12f-44de-af43-6e2afd020116.png)

## How to use
There are five simple steps to use it<br>
* Instantiate an object
* Assign data
* Set model
* Train the network
* Predict

### Example 1
Document **"exampleHeightAndWeight.py"**<br>
* In this example the neural network will predict if one person is under, normal or over weight<br>
* For input let's given height (cm) and weight (kg)<br>
* For output let's given "1 0 0" for under weight, "0 1 0" for normal weight and "0 0 1" for over weight<br>
* **Note:** Remember use real data to get better results.<br>
<br>

**Data input** <br>
![image](https://user-images.githubusercontent.com/106128245/175855451-e1e708e1-799f-4b34-b455-f16be872ee44.png)

**Data output** <br>
![image](https://user-images.githubusercontent.com/106128245/175855492-f07ed22f-7dc3-4a84-98d5-8d66c5b34baa.png)
<br>

### Instantiate an object
![image](https://user-images.githubusercontent.com/106128245/175855828-21eb053a-6d33-474e-a4c2-a5ee114391d4.png)

### Assign data
![image](https://user-images.githubusercontent.com/106128245/175855892-9f2e585b-2e64-4ade-b2f6-41360f3ee042.png)

### Set model
* In this case there are 8 input layers, 10 hidden and 3 of output.
* Each layer is separated with a comma.
* For input and hidden layers doesn't matter how much you wan to add.
* The size of output layer must be equals to size of row data output, we want "1 0 0", "0 1 0" or "0 0 1", so the size is 3.<br>
![image](https://user-images.githubusercontent.com/106128245/175855936-b569fc35-e6b3-43c1-846e-88be6b35895e.png)

### Train the network
* Limit of iterations for the neural network<br>
![image](https://user-images.githubusercontent.com/106128245/175856877-fb1d82cb-3c65-4960-aef7-15d6f17a4ba2.png)

### Predict
* Receive two values, an array with the data we want predict and a boolean.
* Return an array with solution.
* If boolean is "True" will show a message "Prediction: [values]".
* If boolean is not given or is "False" the message will not be displayed. <br>
![image](https://user-images.githubusercontent.com/106128245/175857220-a569c5bf-da91-4c09-8dbd-19a80d428923.png)

### Outputs
* You can use any BIM calculator to check results.<br>
![image](https://user-images.githubusercontent.com/106128245/175858135-6ee8dd2b-6c87-4acb-ac94-8c8de645c5f7.png)


