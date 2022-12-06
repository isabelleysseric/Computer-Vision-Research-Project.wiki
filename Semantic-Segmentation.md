<br/>


<p align='center'>
  <a href="https://github.com/isabelleysseric/Computer-Vision-Research-Project">Computer-Vision-Research-Project</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://github.com/isabelleysseric/Computer-Vision-Research-Project/wiki">Computer-Vision-Research-Project</a> (Wiki)
  &nbsp; • &nbsp;<a href="http://vision.gel.ulaval.ca/fr/about/index.php">LVSN</a> (Research Laboratory)
  &nbsp; • &nbsp;<a href="https://iid.ulaval.ca/">Institut intelligence et données (IID)</a> (research Institute)
  &nbsp; • &nbsp;<a href="https://sentinellenord.ulaval.ca/projets-de-recherche/design-biophilique-dans-larctique-co-creation-communautaire">Sentinelle Nord</a> (Project)
  &nbsp; • &nbsp;<a href="http://vision.gel.ulaval.ca/~jflalonde/students/">J-F Lalonde Group</a> (Team)
  &nbsp; • &nbsp;<a href="http://wcours.gel.ulaval.ca/GIF4105/index.html">Algorithmic Photography</a> (Course)<br/><br/>
  <a href="https://github.com/isabelleysseric">isabelleysseric</a> (GitHub)
  &nbsp; • &nbsp;<a href="https://isabelleysseric.com/">isabelleysseric.com</a> (Portfolio)
  &nbsp; • &nbsp;<a href="https://www.linkedin.com/in/isabelleysseric/">isabelleysseric</a> (LinkedIn)<br/>
</p>
<br/>
<br/>

<p align='center'>
  <img src="https://miro.medium.com/max/640/1*wbaUQkYzRhvmd7IjKJjjCg.gif" /><br/>
  Figure – Semantic Segmentation.<br/>
</p>
<br/>
<br/>


## Introduction
<p align='justify'>Semantic segmentation or image segmentation consists in classifying each pixel of the image according to the category to which it belongs.</p>
<br/>
<br/>


## Type of of Image Segmentation 
* [Semantic Segmentation](https://paperswithcode.com/task/semantic-segmentation): It involves arranging the pixels in an image based on semantic classes. It assigns a class label to each pixel 
* [Instance Segmentation](https://paperswithcode.com/task/instance-segmentation): It involves classifying pixels based on the instances of an object (as opposed to object classes). It detects and segments each object instance.
* [Panoptic Segmentation](https://arxiv.org/abs/1801.00868): It involves as a combination of semantic and instance segmentation. It detects and segments each object instance while assigning a class label to each pixel.<br/>
<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/type_segmantation.png" /><br/>
  Figure – Types of segmentation.<br/>
</p>
<br/>
<br/>


## Network Architectures

The convolutional neural network architecture consists of stacking several blocks:<br/>
* **Convolution layer (CONV)** which processes the data and it used to extract the various features from the input images with kernel (filter);<br/>
* **Pooling layer (POOL)**, which compresses the information by reducing the size of the of the convolved feature map (sub-sampling);<br/>
* **Dropout layer (ReLU, Sigmoïde, TanH, Softmax)**, it served to cancel the contribution of certain neurons;<br/>
* **Fully connected (FC) layer**, it's the last few layers and it used to connect the neurons between two different layers;<br/>
* **Loss layer (LOSS)**.<br/>

<p align='center'>
  <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Typical_cnn_fr.png" /><br/>
  Figure – Standard architecture of a convolutional network.<br/>
</p>
<br/>
<br/>


* [LeNet](https://en.wikipedia.org/wiki/LeNet) (1998): is a CNN structure proposed by LeCun and it's a simple CNN.<br/>

* [AlexNet](https://en.wikipedia.org/wiki/AlexNet) (2012): It's designed by **Alex** Krizhevsky in collaboration with Ilya Sutskever and Geoffrey Hinton. AlexNet contained eight layers: the first five were convolutional layers, some of them followed by max-pooling layers, and the last three were fully connected layers. AlexNet is considered one of the most influential papers published in computer vision, having spurred many more papers published employing CNNs and GPUs to accelerate deep learning.[0]<br/>

* [U-Net](https://arxiv.org/abs/1505.04597) (2015): (medical field) It's a CNN that was developped for biomedial image segmentation in and its architecture was modified and extended to work with fewer training images and to yield more precise segmentations. It performs upsampling operations, so it can be thought of as an encoder (left part) followed by a decoder (right part) <br/>

* [ResNet](https://en.wikipedia.org/wiki/AlexNet) (2015):  It's a **Res**idual **N**eural **N**etwork and it's the first working very deep feedforward neural network with hundreds of layers, much deeper than previous neural networks. <br/>

* [**VGG**](https://arxiv.org/abs/1409.1556) (2014) is a Very Deep Convolutional Networks (VGGNet) for Large-Scale Image Recognition<br/>

* [**SqueezeNet**](https://arxiv.org/abs/1602.07360) (2016): The “fire” module in SqueezeNet, consisting of a squeeze and an expand.<br/>

* [**Inception**](https://arxiv.org/pdf/1409.4842v1.pdf) (2015) or GoogleNet is a famous ConvNet trained on Imagenet.<br/>

* [**Xception**](https://arxiv.org/abs/1610.02357) (2016) is an extension of the Inception architecture which replaces the standard Inception modules with depthwise separable convolutions. <br/>
<br/>

<p align='center'>
  <img src="https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/u-net-architecture.png" /><br/>
  Figure – U-Net architecture.<br/>
</p>
<br/>
<br/>


## Models

* [**FCN**](https://people.eecs.berkeley.edu/~jonlong/long_shelhamer_fcn.pdf) is a Fully Convolutional Network (FCN) is a Convolutional Neural Network (CNN) with no fully connected layers that have been replaced by convolutional layers with 1 x 1 kernel. It only performs convolution operations (and downsampling or oversampling).<br/>
**Problem**: The problem in FCNs is that by propagating through several alternating convolution and clustering layers, the resolution of the output feature maps is undersampled and therefore direct FCN predictions are generally low resolution, resulting in relatively fuzzy object boundaries.<br/><br/>

* [**Fast R-CNN**](https://arxiv.org/abs/1504.08083) is a Fast Region-based Convolutional Network method for object detection;<br/><br/>

* [**Faster R-CNN**](https://arxiv.org/abs/1506.01497) is an RPN is a fully convolutional network that simultaneously predicts object bounds and objectness scores at each position for Real-Time Object Detection;<br/><br/>

* [**Mask R-CNN**](https://arxiv.org/abs/1703.06870): it's **Faster R-CNN** + **FCN**. It's a high-quality segmentation mask for each instance;<br/><br/>

* [**Mesh R-CNN**] it's a **Mask R-CNN** + **Mesh**. It'a augments Mask R-CNN with a mesh prediction branch that outputs meshes.

* [**DeepLab**](https://arxiv.org/pdf/1412.7062.pdf): **FCN** + **Convolution atreuse** pour le sur-échantillonnage.<br/><br/>

  * [**Deeplab (Deeplabv1)](https://arxiv.org/pdf/1412.7062.pdf)** in 2014-> **FCN** + **Convolution atreuse** <br/>
    **Challenge 1**: Reduced Feature Resolution<br/>
    **Challenge 2**: Reduced location accuracy due to DCNN invariance<br/><br/>

  * [**Deeplab (Deeplabv2)](https://arxiv.org/abs/1412.7062)** in 2016 -> **FCN** + **Atrous Convolution** + **Atrous Spatial Pyramid Pooling (ASPP)**
    **Challenge**: existence of objects at several scales<br/>

  * [**Deeplab (Deeplabv3)**](https://arxiv.org/abs/1706.05587) in 2017 -> **FCN** + **Separable Atrous Convolution** + **Deep Separable Convolution** to increase computational efficiency.<br/>
    **Challenge**: Capture sharper object boundaries by gradually recovering spatial information.<br/><br/>

  * [**HoHoNet**](https://arxiv.org/abs/2011.11498) (2020): It's a versatile and efficient framework for holistic understanding of an indoor 360-degree panorama using a Latent Horizontal Feature (LHFeat). On the tasks of layout estimation and semantic segmentation, HoHoNet achieves results on par with current state-of-the-art. .<br/>

<br/>

<p align='center'>
  <img src="https://github.com/isabelleysseric/Computer-Vision-Research-Project/blob/master/images/modeles_deeplabv3_and_hohonet.png" /><br/>
  Figure – Deeplab & HoHoNet models.<br/>
</p>
<br/>
<br/>


## Datasets
* **2D datatset**
  * [**COCO Detection dataset**](https://cocodataset.org/#detection-2020)
* **3D dataset for panoramic images**
  * [**Zillow dataset**](https://github.com/zillow/zind)[1]
The Zillow Indoor Dataset (ZInD) provides extensive visual data that covers a real world distribution of unfurnished residential homes.
It consists of primary 360º panoramas with annotated room layouts, windows, doors, and openings (W/D/O), merged rooms, secondary localized panoramas, and final 2D floor plans.<br/><br/>
  * [**Panoramic Video Panoptic Segmentation Dataset**](https://paperswithcode.com/dataset/panoramic-video-panoptic-segmentation-dataset)
  * [**Matterport3D dataset**](https://niessner.github.io/Matterport/)[2] <br/>
  * [**Stanford2D3D dataset**](https://github.com/alexsax/2D-3D-Semantics)[3] <br/>


<p align='center'>
  <img src="https://raw.githubusercontent.com/alexsax/2D-3D-Semantics/master/assets/figure_1.jpg" /><br/>
  Figure – Stanford 2D3D dataset.<br/>
</p>
<br/>
<br/>


## Ressources
[1] Article [*Zillow Indoor Dataset: Annotated Floor Plans With 360o Panoramas and 3D Room Layouts*](https://openaccess.thecvf.com/content/CVPR2021/papers/Cruz_Zillow_Indoor_Dataset_Annotated_Floor_Plans_With_360deg_Panoramas_and_CVPR_2021_paper.pdf) from the IEEE Conference on Computer Vision and Pattern Recognition (CVPR 2021) and the [Zillow dataset](https://github.com/zillow/zind).<br/>
[2] Article [*Matterport3D: Learning from RGB-D Data in Indoor Environments*](https://arxiv.org/abs/1709.06158) from International Conference on 3D Vision (3DV 2017) and the [Mattrport3D dataset](https://niessner.github.io/Matterport/).<br/>
[3] Website for the information and [Stanford 2D3D dataset](https://github.com/alexsax/2D-3D-Semantics)<br/>
[4] Article [Semantic Segmentation — Popular Architectures](https://towardsdatascience.com/semantic-segmentation-popular-architectures-dff0a75f39d0) writes by Priya Dwivedi on [Towards Data Science](https://towardsdatascience.com/?source=post_page-----dff0a75f39d0--------------------------------)<br/>
[0] Article from Wikipedia on [*AlexNet*](https://en.wikipedia.org/wiki/AlexNet)<br/>
[00] Article from Wikipedia on [*ResNet*](https://en.wikipedia.org/wiki/Residual_neural_network) architecture<br/>
<br/> 
<br/>


## Tutoriels
<br/>
<br/>

