# Neural Models #

This page is still under construction, testing and/or training alternative models is definitely not for beginners. If you want to help testing/share your findings, feel free to get in contact via issue #217 or send a message to the editors.

---

## Introduction to models ##

Next to the mentioned VGG 19 and NIN models, there are other models available which can be used with neural-style. This page aims to list most of them, what they do, when to use them, how to use them, how they perform and where to get them. It is recommended to _never_ remove the pre-installed files in your /neural-style-master/models folder.

### What are neural models

Neural models themselves are quite complicated, some see them as the beginnings of AI while others see them as a gimmick. For neural style however, they are ways to roughly interpret your image like a human would. But some people see a half-empty glass while others half-full, some people see a bunch of barf on a white piece of paper, others see true art. The same can be said for different neural styles, depending on how they are coded and what they have experienced, they interpret things differently.

**Trained models vs untrained networks**

Neural networks need to be trained with images in order to be useful in neural-style. One should understand the difference between a structure of a neural network and a fully trained model, roughly like a difference between a computer without or with software. 

VGG19, for instance, refers to a certain neural network structure defined in the deploy (or train) prototxt file. When we talk of VGG19 model which we use in neural-style we are actually referring to a VGG19 network trained with ILSVRC image dataset to classify images. You should be aware of that there can (and do) exist VGG19 networks trained differently, and that this can make a difference how they behave in neural-style. A model trained with different data will respond differently to features in images. In fact, on this page you will find pointers to several differently trained models based on VGG16 and VGG19. They all share the same structure (VGG16 or VGG19 respectively, so that the same prototxt file works) but the weights contained in the .caffemodel file are different, causing the model behave in a different way. Note that ___weight___ here refers to the weights affecting the operation of the artificial neural cells within the model, not the weight parameters in neural-style.  



### Installing new models

Neural-style should work with models in .caffemodel format unless they contain features not supported in torch, (like AlexNet which needs GROUP).

A model exist out of 2 files: a **.caffemodel** and a **.prototxt**, the .caffemodel file is the actual model and the .prototxt describes the structure of the neural network. These models can in theory be copied to any folder in your /neural-style-master folder, but it's recommended to copy them to your /neural-style-master/models folder to keep things organized. If you decide to copy them somewhere else you'll have to modify the commands somewhat.

NOTE: If you start experimenting with additional models, it may be a good practice to create subdirectories in the models directory, becauser there is no convention for naming models, so you may find several different files named model.caffemodel and train.prototxt.

For using a model in neural-style, you need a prototxt with either "deploy" or "train" in the filename. In many cases, a deploy prototxt is not provided, and a train.prototxt also has the necessary contents to describe the network. Prototxt files named "solver" contain settings for the training process. 

### Basic usage

To use the newly installed models you'll have to call them using the parameters `-model_file models/[modelname]` and `-proto_file models/[protoname]` In which [modelname] and [protoname] are the full names of the files with their extension.
Next to that you also have to call different layers with `-content_layers` and `-style_layers`, which layers have to be called differs for each model. You can find which have to be called in the .prototxt file like this:

layers {

  bottom: "conv1_1"

  top: "conv1_1"

  name: "relu1_1" //This is the name you'll use for the `-content_layers` and `-style_layers`

  type: RELU  //The type **needs** to be RELU

}

Write down all the type: RELU layers and then separate them by comma's, in the end it could should look like this.

    -content_layers relu2,relu5,relu8,relu11 -style_layers relu2,relu5,relu8,relu11
Note that you have to call the exact same layers for both the content and the style.

Comment: You CAN use or omit layers freely for content and style according to what you want or if you want to experiment. Different layers contribute to the result in different ways. But you need to give the layers explicitly for both style and content. Note also that higher layers may give in smaller loss values, so you omit some lower layers you might want increase content weight accordingly.

**NIN example**

    th neural_style.lua -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/nin_imagenet_conv.caffemodel -proto_file models/train_val.prototxt -content_layers relu0,relu3,relu7,relu12 -style_layers relu0,relu3,relu7,relu12
## Model List
This section will try to list most working models and all their details, anyone can add their findings using the following skeleton:

---

**_model name_** by **_company/creator/group_**

_short description of the model, what it is trying to achieve, what the results were and how it performed_

Model file: _fullmodelname_.caffemodel

Proto file: _fullprotoname_.prototxt

Layers used: _relulayer#_,_relulayer#_,_relulayer#_,_relulayer#_,_relulayer#_

Basic command:    

    th neural_style.lua -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/fullmodelname.caffemodel -proto_file models/fullprotoname.prototxt -content_layers relulayer#,relulayer#,relulayer#,relulayer#,relulayer# -style_layers relulayer#,relulayer#,relulayer#,relulayer#,relulayer#

Source: [link to where caffemodel and prototxt can be downloaded](https://about:blank)

---

**VGG-19** by **VGG team**

The standard caffemodel used in neural style, this one should already be installed. Creates good results without tweaking, but uses a high amount of resources even with smaller images. The normalized version is also present.

Model file: VGG_ILSVRC_19_layers.caffemodel **or** vgg_normalised.caffemodel

Proto file: VGG_ILSVRC_19_layers_deploy.prototxt

Layers used: relu1_1,relu2_1,relu3_1,relu4_1,relu5_1

Basic command:

    th neural_style.lua -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/VGG_ILSVRC_19_layers.caffemodel -proto_file models/VGG_ILSVRC_19_layers_deploy.prototxt -content_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1 -style_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1

Normalized command:

    th neural_style.lua -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/vgg_normalised.caffemodel -proto_file models/VGG_ILSVRC_19_layers_deploy.prototxt -content_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1 -style_layers relu1_1,relu2_1,relu3_1,relu4_1,relu5_1

Source: [Github](https://gist.github.com/ksimonyan/3785162f95cd2d5fee77#file-readme-md)

---

**NIN-Imagenet** by **ImageNet project**

A small caffemodel using the Imagenet, uses using fewer resources and can therefor be used to achieve higer resolution images. May need heavy tweaking to achieve reasonable results.

Model file: nin_imagenet_conv.caffemodel

Proto file: train_val.prototxt

Layers used: relu0,relu3,relu7,relu12

Basic command:

    th neural_style.lua -style_image [image1] -content_image [image2] -output_image [outimage] -model_file models/nin_imagenet_conv.caffemodel -proto_file models/train_val.prototxt -content_layers relu0,relu3,relu7,relu12 -style_layers relu0,relu3,relu7,relu12

Source: [Google Drive](https://drive.google.com/folderview?id=0B0IedYUunOQINEFtUi1QNWVhVVU&usp=drive_web)

---
**List of working caffemodels**

These have yet to be converted to the skeleton format because need testing to see what results they can achieve and how much resources they use

* VGGs versions with fewer layers (VGG-16, VGG-13 etc)

  -These use less resources but have worse recognition as a result. (via: sdz)

  -htoyryla: For me, VGG16 ILSVRC works very much similar to VGG19 ILSVRC. On the other hand, the memory footprint is not significantly smaller either. Note also that there are several different trained VGG16 models (see below). 

* VGG Face for face recognition

  -This one is trained to recognize faces, though it has not produced great results (via: Hannu)

  -download from http://www.robots.ox.ac.uk/~vgg/software/vgg_face/ (vgg_face_caffe.tar-gz)
  
  -this network was trained to recognize the faces of celebrities. I (htoyryla) have tried to use it to process portrait photos without much success. See http://liipetti.net/erratic/2016/02/19/the-endless-possibilities-of-neural-networks/ . It seems to me that the model does not generalize well for facial features (which would be needed for processing portraits). 

* VGG Places for landscapes/cityscapes

  -Produced good results for landscapes and cityscapes (via: Hannu)

  -Download files from http://places.csail.mit.edu/downloadCNN.html (Link for Places205-VGG). VGG-16 CNN trained on 205 scene categories of Places Database with  2.5 million images.

 -memory usage typical for VGG16, around 3.8G on CPU for default images at 512px. 

* VGG deeplab

  -there are many VGG16 models trained differently at http://ccvl.stat.ucla.edu/ccvl

  -start from model.caffemodel, train.prototxt from  http://ccvl.stat.ucla.edu/ccvl/DeepLab/ , they work well with neural-style defaults, memory usage similar typical to VGG16, around 3.8G on CPU for default images at 512px.

  -Tested the [FOV model](http://ccvl.stat.ucla.edu/ccvl/DeepLab-LargeFOV/). Can create square images up to 680px with the opencl backend and 8GB VRAM, CUDA performance should be better. adam has almost no effect on VRAM usage. (via:sdz)

  -FOV has [great results](http://imgur.com/a/saJLS) with "long" images even with adam, other types of images have slightly worse results than a normal VGG-16 model. Note that long images can be used with a higher `-image_size` (via: sdz)

* VGG codalab

  - htoyryla: found out that the VGG19 from codalab site is identical to the VGG19 ILSRVC which is the default in neural-style

* [Places_CNDS_models](https://github.com/lwwang/Places_CNDS_model)

  - Did not work when using all layers, but after i specified certain layers it would produce [good results](http://imgur.com/a/aSh2X)

  - Great resource use, got up to 1500px with 8GB of VRAM, comparable to the NIN model.

  - These layers were specified: `relu1,relu2,relu3_1,relu3_2,relu4_1,relu4_2,relu5_1,relu5_2`

---

This is it for now, more testing and time is needed to test all the other available models, you can find more models and information about them below, feel free to test them for yourself and add them to this wiki using the provided skeleton.

## Sources

[Caffe Model Zoo documentation](http://caffe.berkeleyvision.org/model_zoo.html)

[The Model Zoo on Github](https://github.com/BVLC/caffe/wiki/Model-Zoo)

[Hannu's blog, testing with different neural models](http://liipetti.net/erratic)

Many thanks to Hannu (htoyryla) for informing me about this, he'll probably correct all mistakes I unknowingly made in this article, be it direct or indirect.