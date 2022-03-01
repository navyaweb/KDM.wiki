# Team members

Navya Yarlagadda(16315605)

Yogi Siva Geethika Chekuri(16319991)

# You tube link: https://youtu.be/cuEwwOF6F7A

# KDM In class programming(ICP)-6

# Description:

Finding the difference between the coherence values after performing multiple runs on the code

Installing pyLDAvis

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_00_48%20AM.png)


Importing all the libraries 

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_01_09%20AM.png)



Reading the data from the data set and perform tokenization

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_06_13%20AM.png)


# Run the source code multiple times to Picking the three hyper parameters, record the coherence code and perform the visulaization

# Run 1:

Values changed are:

Number of topics:7

Alpha value: Auto

Number of passes:15

![](https://github.com/navyaweb/KDM/blob/main/Screenshot%20(684).png)

Coherence Score:0.4333

![](https://github.com/navyaweb/KDM/blob/main/Screenshot%20(685).png)

Comparing the similarity score:

![](https://github.com/navyaweb/KDM/blob/main/Screenshot%20(686).png)


Visualization:

![](https://github.com/navyaweb/KDM/blob/main/Screenshot%20(687).png)

# Run 2:

Values changed are:

Number of topics:10

Alpha value:0.01

Number of passes:10

Coherence Score:0.4332

# Run 3:

Values changed are:

Number of topics:8

Alpha value: Auto

Number of passes:20

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_33_25%20AM.png)


Coherence Score:0.4289

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_33_36%20AM.png)

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_33_44%20AM.png)

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%2011_33_54%20AM.png)


# Run 4:

Values changed are:

Number of topics:6

Alpha value: Auto

Number of passes:20

Coherence Score:0.4276

# Run 5:

Values changed are:

Number of topics:10

Alpha value: Symmetric

Number of passes:17

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_42_48%20PM.png)

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_42_57%20PM.png)




Coherence Score:0.4343
# Run 6:

Values changed are:

Number of topics:8

Alpha value:0.01

Number of passes:24

Coherence Score:0.4230

# Run 7:

Values changed are:

Number of topics:7

Alpha value: Auto

Number of passes:10

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_39_59%20PM.png)

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_40_07%20PM.png)



Coherence Score:0.4343


# Run 8:

Values changed are:

Number of topics:8

Alpha value:0.01

Number of passes:24

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_46_08%20PM.png)

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_53_03%20PM.png)


Coherence Score:0.4230

# Run 9:

Values changed are:

Number of topics:10

Alpha value:0.01

Number of passes:10
![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_52_39%20PM.png)

![](https://github.com/navyaweb/KDM/blob/main/ICP%206.ipynb%20-%20Colaboratory%20-%20Google%20Chrome%202_28_2022%209_47_57%20PM.png)


Coherence Score:0.4332

# Run 10:

Values changed are:

Number of topics:5

Alpha value: Auto

Number of passes:25

Coherence Score: 0.4836

Visualization:

# Compare the coherence Score with hyper parameter values among each other with base coherence score = 0.423


As the number of topics are reduced coherence value decreases 

Increasing the number of passes and setting the alpha value to symmetric yields a higher coherence score 

Lesser the number of topics least is the coherence value 

A higher alpha value will give a higher coherence score 

# Justifying the selection of the input parameters

## Number of Topics

Coherence score increases with increase in number of topics

The range we used is 1 to 10

## Alpha value : symmetric, Auto

Alpha value set to symmetric is calculated as 1/Number 0f topics

Auto is used to set the best values for the hyper parameters

# After running the set of 10 runs for the LDA model 

The best run we get from the all the values is

Run : Run 10

We get the best value from the number of passes as : 25
with alpha value : Auto
and with number of topics as : 5

![](https://github.com/navyaweb/KDM/blob/main/table.png)








 






  