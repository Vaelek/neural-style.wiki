# Neural Models #

This page is still under construction, testing and/or training alternative models is definitely not for beginners.

---

## Introduction to models ##

Next to the mentioned VGG 19 and NIN models, there are other models available which can be used with neural-style. This page aims to list most of them, what they do, when to use them, how to use them, how they perform and where to get them. It is recommended to _never_ remove the pre-installed files in your /neural-style-master/models folder.

### What are neural models

Neural models themselves are quite complicated, some see them as the beginnings of AI while others see them as a gimmick. For neural style however, they are ways to roughly interpret your image like a human would. But some people see a half-empty glass while others half-full, some people see a bunch of barf on a white piece of paper, others see true art. The same can be said for different neural styles, depending on how they are coded and what they have experienced, they interpret things differently.

**Trained vs untrained**

When browsing the web, neural models are specified as either "trained" or "untrained", trained basically means experienced, the model has a set way to interpret things. Untrained models are inexperienced, they can still be trained to interpret things in a specific way. On this wiki pages we'll mostly mention trained models, as untrained models can be too unpredictable. This wiki won't teach you how to train untrained models.

### Installing new models

Before you begin installing everything with "neural model" in the title from github, realize that not every neural model will work. If a model has specific dependencies other than torch, like AlexNet which needs GROUP, expect them to fail.

A model exist out of 2 files: a **.caffemodel** and a **.prototxt**, the .caffemodel has all the data and the .prototxt has the deployment instructions for said data. These models can in theory be copied to any folder in your /neural-style-master folder, but it's recommended to copy them to your /neural-style-master/models folder to keep things organized. If you decide to copy them somewhere else you'll have to modify the commands somewhat.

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

  -

* VGG Face for face recognition

  -This one is trained to recognize faces, though it has not produced great results (via: Hannu)

  -

* VGG Places for landscapes/cityscapes

  -Produced good results for landscapes and cityscapes (via: Hannu)

  -Download files from http://places.csail.mit.edu/downloadCNN.html (Link for Places205-VGG). VGG-16 CNN trained on 205 scene categories of Places Database with  2.5 million images.

 -memory usage typical for VGG16, around 3.8G on CPU for default images at 512px. 

* VGG deeplab

  -there are many VGG16 models trained differently at http://ccvl.stat.ucla.edu/ccvl

  -start from model.caffemodel, train.prototxt from  http://ccvl.stat.ucla.edu/ccvl/DeepLab/ , they work well with neural-style defaults, memory usage similar typical to VGG16, around 3.8G on CPU for default images at 512px.

* VGG codalab

  -

---

This is it for now, more testing and time is needed to test all the other available models, you can find more models and information about them below, feel free to test them for yourself and add them to this wiki using the provided skeleton.

## Sources

[Caffe Model Zoo documentation](http://caffe.berkeleyvision.org/model_zoo.html)

[The Model Zoo on Github](https://github.com/BVLC/caffe/wiki/Model-Zoo)

[Hannu's blog, testing with different neural models](http://liipetti.net/erratic)

Many thanks to Hannu (htoyryla) for informing me about this, he'll probably correct all mistakes I unknowingly made in this article, be it direct or indirect.