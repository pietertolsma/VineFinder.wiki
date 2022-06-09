_TL:DR; We investigate whether UNet is able to identify strong points on vine tomatoes where a mechanical arm can latch on to. Based on 60 labeled images, we get acceptable results within hours of training. Since the labeling process is expensive, we discuss possibilities for active learning to further increase the accuracy of this model._

## Introduction
Data labeling is a notoriously expensive and tedious activity, especially when it comes to image segmentation. In this post, we attempt to find out whether we can use active learning to make efficient use of a large unlabeled collection of vine tomato images.

Our goal is to train the model to predict appropriate gripping points on vine tomatoes; the spots where the main branch is the strongest. We will do this using image segmentation (see figure below). The results of this project will be used for research on developing automated vine tomato pickers. 

![Tomato vine segmentation example](https://user-images.githubusercontent.com/10885710/172363483-e31b5a97-8ad6-471f-ba58-4220e1065639.png)

### Context and Dataset
Originally, Aris BV provided us with hundreds of images of collections of vine tomatoes laying in a blue crate. This dataset was augmented by Jens Zuurbier, who created an automated way of saving the parts of the image that contain a single vine tomato. 

![Screenshot 2022-06-08 at 15 14 48](https://user-images.githubusercontent.com/10885710/172625754-77dd2538-269f-46c8-96b8-722435259620.png)

We received the dataset unlabeled, which motivated us to look into efficient ways of annotating.
For this, we use [CVAT](https://cvat.org), a tool that makes annotating segmentations a little easier. In total, we annotated 60 images, where we use 50 images for train and 10 for test.


## UNet
Explain why [UNet](https://arxiv.org/abs/1505.04597) is the appropriate model

The task of image segmentation is to take an image and devide it into several smaller fragments. So this means it needs to output an image of the same size but with the image devided into different segments. In our case it means that it needs to choose for every pixel if it is part of a picking region or not. The architecture of UNet is designed for this task. It was first designed for image medical image segmentation. But it worked so well that is now used for many other image segmentation tasks. The goal of UNet was to design a training strategy that relies on the strong use of data augmentation to use the available annotated samples more efficiently. Prior results show that this network can be trained on very few images (in the original paper they use a training set of 30 images to get results) and still perform very well. Because we started our project with no annotated images we wanted a network that could perform well on a small training set. Therefore we choose to use UNet for this segmentation task. 

UNet has two paths. The first path is an encoder which is used to capture the context in the image. This encoder consists of convolutional and max pooling layers. The second path is the decoder path. This decoder consists of de transposed convolution layers. Between the encoder and decoder path there are skip connections that connect the previous outputs with the layer in the decoder blocks. So UNet first learns a feature mapping of an image, then it uses this same feature mapping to expand this vector to a segmented image.

![UNet architecture](https://user-images.githubusercontent.com/10885710/172623967-1b91926a-7d92-4cc2-b621-f0d789088763.png)
_[Image Source](https://arxiv.org/abs/1505.04597)_


## Active learning
Active learning is a method that can be used if there is access to a lot of data but it will be infeasible to annotate everything. In our example, we have 770 of images from a tomato plant and we want to annotate these images with a pixel mask. A very useful tool to do this by hand is to use CVAT for example (https://github.com/openvinotoolkit/cvat). But every image takes around 3 minutes to annotate. Multiply this by the total amount of images, and it already takes 39 hours to annotate all the images without taking a break. With active learning, the goal is to find a clever way to find data that we are going to annotate. In active learning there are to ways to find these images:
-	Uncertainty Sampling: Try to find images the model isn’t certain about, as a proxy of the model being wrong about the image.
-	Diversity sampling: Try to find images that represent the diversity existing in the images that weren’t annotated yet.

https://jacobgil.github.io/deeplearning/activelearning


## Method 
### Seeding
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
In the limited time window, we are quite pleased with the results. As with any project, we are left with some open questions.

### Appropriate evaluation score
Our segmentation task is somewhat nontrivial; we want to identify good picking points for the mechanical arm to latch on to, but we do not care so much if it does not find all the right points (since we only need one). Moreover, we want to punish the model if it identifies weak parts of the vine as good picking points.

For this, a standard score such as dice loss does not provide us with the type of accuracy that we desire.

### Detecting confidence
Ideally, we would have a method to determine the confidence on predictions of unseen data. Using that, we could automatically select images where the model is uncertain and train the model on those type of images.


# References
https://towardsdatascience.com/u-net-b229b32b4a71#:~:text=Convolutional%20Neural%20Networks%20gave%20decent,in%20many%20other%20fields%20after.

