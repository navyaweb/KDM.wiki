# Team Members:

Navya Yarlagadda(16315605)

Yogi Siva Geethika Chekuri(16319991)

# You tube link: https://youtu.be/0aVSL33YZuU
# KDM In class programming(ICP)-11

# Description

Using the Tensor Flow and Keras libraries library for executing the CNN model. The installation of required python libraries Keras.models, Keras.datasets, Ipython. The datasets used for the CNN model and autoencoders are mnist handwritten digits dataset and the cifar10 dataset.
### Importing different libraries and loading the data set
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_52_20%20AM.png)
### Creating an encoder and decoder to reduce the size of input file
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_52_32%20AM.png)
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_52_39%20AM.png)
### we use the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. 
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_52_59%20AM.png)
### Visualizing the results
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_53_13%20AM.png)
### Normalizing and reshaping the images
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_53_48%20AM.png)
### Compiling the model using sequential and functional class
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_53_58%20AM.png)
### Training the model for 30 epochs
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_54_30%20AM.png)
 
### Making predictions using model 
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_54_39%20AM.png)

# Use the source code for CNN and run it on a different data set
### Importing the libraries
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_54_51%20AM.png)
### Downloading the data set and setting the encoding size of input data 
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_54_57%20AM.png)
### we use the ADAM optimizer and mean squared error loss (the Euclidean distance/loss) between the input and reconstruction. 
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_55_77%20AM.png)
### Visualizing the results 
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_55_28%20AM.png)
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_55_41%20AM.png)
### Training and reshaping the images
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_55_48%20AM.png)
### Creating a model
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_56_34%20AM.png)
### Adding different layers to model and displaying the summary
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_56_46%20AM.png)
### Compiling the model 
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_56_55%20AM.png)
### Plotting the model
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_57_06%20AM.png)
### Predicting the model
![](https://github.com/navyaweb/KDM/blob/main/ICP11.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%204_25_2022%2010_57_06%20AM.png)
# Accuracy of the model is 70.3%
# Describing the data set
The CIFAR-10 dataset (Canadian Institute For Advanced Research) is a collection of images that are commonly used to train machine learning and computer vision algorithms. It is one of the most widely used datasets for machine learning research. The CIFAR-10 dataset contains 60,000 32x32 color images in 10 different classes. The 10 different classes represent airplanes, cars, birds, cats, deer, dogs, frogs, horses, ships, and trucks. There are 6,000 images of each class.
This dataset is used in Deep Learning for testing models of Image Classification. It has 60,000 color images comprising 10 different classes. The image size is 32x32 and the dataset has 50,000 training images and 10,000 test images.
# Hyper parameters used in the data set to train and develop the CNN model for classification of cifar10 dataset is as follows:
num_filters = 8
filter_size = 3
pool_size = 2
Gradient optimizer used is adam
Categorical cross-entropy since there are more than 2 classes
Epochs = 20
# Observations made from ICP execution
The cifar 10 dataset is different that from the mnist dataset, the cifar 10 has images of different object compared to mnist which has handwritten digits in the dataset.
The reshape size for mnist is 28, 28, 1 since it is a grayscale image whereas the cifar10 has an RGB color scheme so after reshaping it will be 32, 32, 3.
There were a few additions to the CNN model and the layers while building the sequential model.
Max pooling is introduced to the model layers.
When the model predicts the images from the test dataset the results match the ground truth i.e the real images in the dataset. The model is able to classify the images into appropriate categories.



 