# Team members

Navya Yarlagadda(16315605)

Yogi Siva Geethika Chekuri(16319991)

# You tube link:  https://youtu.be/OprAw59CbVg

# KDM In class programming(ICP)-10

# Description:

Change the following hyper parameters in the source code and compare your results with the original model

The packages required to perform the execution are imported including various libraries

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%2012_34_04%20PM.png)

Download and read the dataset

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%2012_34_26%20PM.png)

Plot the rating visualization graph and polarity rating graph

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_04_34%20PM.png)


Processing the data and setting the sample size for Positive reviews

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_04_51%20PM.png)

It will allow the sampling of same row more than once

Build a deep model layer and add different layers

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_05_01%20PM.png)


After creating the model we fit the model on our testing dataset to check the accuracy of the model, the batch size is kept as 256 and number of epochs 10

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_05_08%20PM.png)


Evaluation of the model

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_42_27%20PM.png)

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_42_27%20PM.png)


Task a:

Change the following hyper parameters in the source code and compare your results with the original model:

change the train/test ratio and compare your findings with original train/test split (70/30).

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%202_34_20%20PM.png)


Train - test Split ratio 60:40 (Training 60% and testing 40%)

![](https://github.com/navyaweb/KDM/blob/main/KDM_ICP10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_04_51%20PM.png)


Train - test split ratio 80:20 (Training 80% and testing 20%)

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_04_49%20PM.png)


Task b:

Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.

There are 4 layers in the deep learning model and the dropout ratio is set to 0.5

![](https://github.com/navyaweb/KDM/blob/main/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%202_34_27%20PM.png)


There are 5 dense layers in the deep learning model and the dropout ratio is 0.4

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%202_34_27%20PM.png)



There are 5 dense layers in the model and the dropout ratio is set to 0.6

![](https://github.com/navyaweb/KDM/blob/main/10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%2010_36_44%20PM.png)


Task c:

Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.

There are 4 layers in the deep learning model and the dropout ratio is set to 0.5
![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_04_38%20PM.png)



There are 5 dense layers in the deep learning model and the dropout ratio is 0.4

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%201_44_35%20PM.png)



Task d:

Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model.

There are 4 layers in the deep learning model and the dropout ratio is set to 0.5 the sample size is 8000

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_11_14%20PM.png)



 There are 5 dense layers in the deep learning model and the dropout ratio is 0.4 and the sample size is 6000

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_10_45%20PM.png)


There are 4 layers in the model and dropout ratio is set to 0.5 and sample size is 5000
![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_12_04%20PM.png)

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_29_18%20PM.png)


Task e:

Change the batch size and report the difference in model performance if any.

There are 4 layers in the deep learning model with a batch size of 256
![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_29_16%20PM.png)


There are 5 dense layers in the deep learning model and the batch size is 300

![](https://github.com/navyaweb/KDM/blob/main/icp10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%2010_38_10%20PM.png)



There are 5 dense layers in the model and the dropout ratio is set to 0.6 the batch size is 128

![](https://github.com/navyaweb/KDM/blob/main/Screen%20shots/10.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_18_2022%203_08_12%20PM.png)

Report all the changes into a tabular form for easy comparison.

![](https://github.com/navyaweb/KDM/blob/main/icp%20-%20Microsoft%20Word%20(Product%20Activation%20Failed)%204_18_2022%2010_54_56%20PM%20(2).png)

