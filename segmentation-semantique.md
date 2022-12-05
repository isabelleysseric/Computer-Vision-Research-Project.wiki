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


## Introduction
<p align='justify'>Semantic segmentation or image segmentation consists in classifying each pixel of the image according to the category to which it belongs.</p>
<br/>
<br/>

## Semantic Segmentation Type
* Image Segmentation[]
* Instance Segmentation[]
* Panoptic Segmentation[]
<br/>
<br/>


## Network Architectures

The convolutional neural network architecture consists of stacking several blocks:<br/>
* the convolution layer (CONV) which processes the data;<br/>
* the pooling layer (POOL), which compresses the information by reducing the size of the intermediate image (sub-sampling);<br/>
* the correction layer (ReLU, sigmoïde...);<br/>
* the “fully connected” (FC) layer;<br/>
* the loss layer (LOSS).<br/>

<p><a href="https://commons.wikimedia.org/wiki/File:Typical_cnn_fr.png#/media/File:Typical_cnn_fr.png">
  <img src="https://upload.wikimedia.org/wikipedia/commons/5/5b/Typical_cnn_fr.png" 
  alt="Typical cnn fr.png" height="197" width="640"></a><br>By Aphex34 - &lt;a class="external free" 
  href="https://commons.wikimedia.org/wiki/File:Typical_cnn.png"&gt;https://commons.wikimedia.org/wiki/File:Typical_cnn.png&lt;/a&gt;, <a 
  href="https://creativecommons.org/licenses/by-sa/4.0" title="Creative Commons Attribution-Share Alike 4.0">CC BY-SA 4.0</a>, <a 
  href="https://commons.wikimedia.org/w/index.php?curid=103666956">Link
</a></p>

<p align='center'>
  <img src="https://commons.wikimedia.org/wiki/File:Typical_cnn_fr.png#/media/File:Typical_cnn_fr.png" /><br/>
  Figure – Standard architecture of a convolutional network.<br/>
</p>
<br/>
<br/>

* U-Net: (medical field) It performs upsampling operations, so it can be thought of as an encoder (left part) followed by a decoder (right part)
<br/>
<br/>


## Models

* [FCN](http://deeplearning.net/tutorial/fcn_2D_segm.html)<br/>
A Fully Convolutional Network (FCN) is a Convolutional Neural Network (CNN) with no fully connected layers that have been replaced by convolutional layers with 1 x 1 kernel. It only performs convolution operations (and downsampling or oversampling).<br/>
*Problem*: The problem in FCNs is that by propagating through several alternating convolution and clustering layers, the resolution of the output feature maps is undersampled and therefore direct FCN predictions are generally low resolution, resulting in relatively fuzzy object boundaries.

* [Mask RCNN](https://arxiv.org/abs/1703.06870)<br/>


* [Faster RCNN](https://arxiv.org/abs/1506.01497)<br/>
<br/>
<br/>


## Datasets
* 2D
  * COCO Detection[]
* 3D
  * Zillow[]
  * Matterport2D[]
  * Stanford2D3D[]

<br/>
<br/>

## Supports
<br/>
<br/>


## Ressources
[1] Article [*Zillow Indoor Dataset: Annotated Floor Plans With 360o Panoramas and 3D Room Layouts*](https://openaccess.thecvf.com/content/CVPR2021/papers/Cruz_Zillow_Indoor_Dataset_Annotated_Floor_Plans_With_360deg_Panoramas_and_CVPR_2021_paper.pdf) from the IEEE Conference on Computer Vision and Pattern Recognition (CVPR 2021) and the [Zillow dataset](https://github.com/zillow/zind).<br/>
[2] Article [*Matterport3D: Learning from RGB-D Data in Indoor Environments*](https://arxiv.org/abs/1709.06158) from International Conference on 3D Vision (3DV 2017) and the [Mattrport3D dataset](https://niessner.github.io/Matterport/).<br/>
[3] <br/>
<br/>
<br/>


## Tutoriels
<br/>
<br/>


## Instructions
<br/>
<br/>


## Depannage
<br/>
<br/>


<br/>
<br/>

