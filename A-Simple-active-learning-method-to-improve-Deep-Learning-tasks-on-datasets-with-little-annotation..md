The goal of this blog post is to explain a simple active learning method that improves the performance of a neural network with a data set that has very little annotations. This method is applied on a data set with which we can find a picking point from a picture of a tomato branch. This picking point is the point where a robot arm can pick up this tomato branch without damaging this branch. This means it needs to find the place on the main branch where a tomato is not attached. A task which is pretty easy for the human eye. But not so easy for a computer. 

This blog will first give an introduction to this topic. Then active learning is explained a bit further. Then the simple active learning method is explained and the results are shown and discussed. Lastly some other possible ways so solve the tomato picking problem are explained. 

## Introduction
In the real world deep learning can be really suitable to automize certain processes. Unfortunately it is also often the case that to apply deep learning, we need allot of annotated data. This can be very difficult, time consuming and expensive. This is a problem we also encountered when trying to find picking points on tomato trunks with raw tomato images. The task description for a human is simple. Pick up the tomato trunk on the main branch where no side branch is located. For a human there are allot of possibilities and this description is enough to do the task. To explain this task to a computer is much more challenging. In this blog post we will focus on this problem and how to solve this using computer vision. An image of a tomato trunk like image…. is used as the input and the output needs to be a region or point where the tomato trunk can be picked up. We will use a very simple type of active learning to show that with this method it is possible to improve the performance of the neural network. 

## Active learning
Describes the method we first tried without using deep learning

## Method 
Describes the method we use, how much samples we use to train and the results we get


## Does this method work?
Describes why this method works by using it's kernels to explain a bit more

## Discussion
Explain what we learned

# Another way to find a picking region on a tomato branch

