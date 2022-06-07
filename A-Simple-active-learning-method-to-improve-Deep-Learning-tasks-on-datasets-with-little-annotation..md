Data labeling is a notoriously expensive and tedious activity, especially when it comes to image segmentation. In this post, we attempt to find out whether we can use active learning to efficiently train a UNet model on a tomato vine dataset.

The objective is to train the model to predict appropriate gripping points on vine tomatoes; the spots where the main branch is the strongest (see figure below).
![Screenshot 2022-06-07 at 12 57 55](https://user-images.githubusercontent.com/10885710/172363483-e31b5a97-8ad6-471f-ba58-4220e1065639.png)


The goal of this blog post is to explain a simple active learning method that improves the performance of a neural network with a data set that has very little annotations. This method is applied on a data set with which we can find a picking point from a picture of a tomato branch. This picking point is the point where a robot arm can pick up this tomato branch without damaging this branch. This means it needs to find the place on the main branch where a tomato is not attached. A task which is pretty easy for the human eye. But not so easy for a computer. 

This blog will first give an introduction to this topic. Then active learning is explained a bit further. Then the simple active learning method is explained and the results are shown and discussed. Lastly some other possible ways so solve the tomato picking problem are explained. 

## Introduction
In the real world deep learning can be really suitable to automate certain processes. Unfortunately, it is also often the case that to apply deep learning, we need a lot of annotated data. This can be very difficult, time-consuming, and expensive. This is a problem we also encountered when trying to find picking points on tomato trunks with raw tomato images. The task description for a human is simple. Pick up the tomato trunk on the main branch where no side branch is located. For a human, there are a lot of possibilities and this description is enough to do the task. To explain this task to a computer is much more challenging. In this blog post, we will focus on this problem and how to solve this using computer vision. An image of a tomato trunk-like image…. is used as the input and the output needs to be a region or point where the tomato trunk can be picked up. We will use a very simple type of active learning to show that with this method it is possible to improve the performance of the neural network. 

## Active learning
Active learning is a method that can be used if there is access to a lot of data but it will be infeasible to annotate everything. In our example, we have 770 of images from a tomato plant and we want to annotate these images with a pixel mask. A very useful tool to do this by hand is to use CVAT for example (https://github.com/openvinotoolkit/cvat). But every image takes around 3 minutes to annotate. Multiply this by the total amount of images, and it already takes 39 hours to annotate all the images without taking a break. With active learning, the goal is to find a clever way to find data that we are going to annotate. In active learning there are to ways to find these images:
-	Uncertainty Sampling: Try to find images the model isn’t certain about, as a proxy of the model being wrong about the image.
-	Diversity sampling: Try to find images that represent the diversity existing in the images that weren’t annotated yet.

https://jacobgil.github.io/deeplearning/activelearning


## Method 
Describes the method we use, how many samples we use to train, and the results we get


## Does this method work?
Describes why this method works by using its kernels to explain a bit more

## Discussion
Explain what we learned

## An alternative method to find a picking region on a tomato branch

