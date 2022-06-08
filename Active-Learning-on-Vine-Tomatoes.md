_TL:DR; We investigate whether UNet is able to identify strong points on vine tomatoes where a mechanical arm can latch on to. Based on 60 labeled images, we get acceptable results within hours of training. Since the labeling process is expensive, we discuss possibilities for active learning to further increase the accuracy of this model._

## Introduction
Data labeling is a notoriously expensive and tedious activity, especially when it comes to image segmentation. In this post, we attempt to find out whether we can use active learning to make efficient use of a large unlabeled collection of vine tomato images.

The objective is to train the model to predict appropriate gripping points on vine tomatoes; the spots where the main branch is the strongest (see figure below).

![Tomato vine segmentation example](https://user-images.githubusercontent.com/10885710/172363483-e31b5a97-8ad6-471f-ba58-4220e1065639.png)

This blog will first give an introduction to this topic. Then active learning is explained a bit further. Then the simple active learning method is explained and the results are shown and discussed.

The task description for a human is simple. Pick up the tomato trunk on the main branch where no side branch is located. For a human, there are a lot of possibilities and this description is enough to do the task. To explain this task to a computer is much more challenging. In this blog post, we will focus on this problem and how to solve this using computer vision. An image of a tomato trunk-like image…. is used as the input and the output needs to be a region or point where the tomato trunk can be picked up. We will use a very simple type of active learning to show that with this method it is possible to improve the performance of the neural network. 

## Dataset
Explain a bit about the context and dataset details (include some tables)

## UNet
Explain why [UNet](https://arxiv.org/abs/1505.04597) is the appropriate model

The task in image segmentation is to take an image and devide it into several smaller fragments. So this means it needs to output an image of the same size but with the image devided into different segments. In our case it means that it needs to choose for every pixel if it is a picking points or not. The architecture of UNet is designed for this task. 
UNet has two paths. The first path is an encoder which is used to capture the context in the image. This encoder consists of convolutional and max pooling layers. The second path is the decoder path. This decoder consists of de transposed convolution layers. Between the encoder and decoder path there are skip connections that connect the previous outputs with the layer in the decoder blocks.

![UNet architecture](https://user-images.githubusercontent.com/10885710/172623967-1b91926a-7d92-4cc2-b621-f0d789088763.png)
_[Image Source](https://arxiv.org/abs/1505.04597)_



## Active learning
Active learning is a method that can be used if there is access to a lot of data but it will be infeasible to annotate everything. In our example, we have 770 of images from a tomato plant and we want to annotate these images with a pixel mask. A very useful tool to do this by hand is to use CVAT for example (https://github.com/openvinotoolkit/cvat). But every image takes around 3 minutes to annotate. Multiply this by the total amount of images, and it already takes 39 hours to annotate all the images without taking a break. With active learning, the goal is to find a clever way to find data that we are going to annotate. In active learning there are to ways to find these images:
-	Uncertainty Sampling: Try to find images the model isn’t certain about, as a proxy of the model being wrong about the image.
-	Diversity sampling: Try to find images that represent the diversity existing in the images that weren’t annotated yet.

https://jacobgil.github.io/deeplearning/activelearning


## Method 
### Seeding
To start off, we need some manually annotated images. For this, we use [CVAT](https://cvat.org), a tool that makes annotating segmentations a little easier. In total, we annotated 60 images, where we use 50 images for train and 10 for test.

### Generating self-annotated images
Given an input image, we found that the model is able to predict a better mask if we apply a series of transformations to the input image, and combine all predictions.
In total, we input 12 augmented versions of the input and calculate a binary mask for each based on some threshold value. Next, all masks are summed and we set a threshold of 4, meaning that all pixels that had less than 4 predictions classified as gripping point are discarded.

<img width="1148" alt="Generating self annotated images" src="https://user-images.githubusercontent.com/10885710/172372202-d427064b-2c71-42c0-af34-79769e2d2747.png">

### Selection

### Retraining

## Results
![Results](https://user-images.githubusercontent.com/10885710/172622283-b7bd7313-f8ec-4860-8a92-0d2f06909398.png)


## Does this method work?
Describes why this method works by using its kernels to explain a bit more

## Discussion
Explain what we learned and the questions that are left to answer

- How can you find an evaluation metric for this segmentation task to score how well it does?
- When a metric is found, how well does this method work?


# References


