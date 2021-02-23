Some recommendations on the data input pipeline
# Data Loading
## Load all data in memory
If your data is small enough to fit into memory, it might be the easiest way to handle data input. 
However, most of the time your data would be too large to load into memory, especially when working on microscopy images.

## Load data on the fly
In this scenario, a list of filepath is loaded first. During training runtime, a small fraction (batch) of files picked from the list will be read from harddisk. 
In TF2, you could also map python functions to this file list, so that preprocessing steps such as resizing, scaling, augmentations...etc, could be expressed in tensorflow graph operations. By doing so, the execution performance could be further optimized by tensorflow.
See [here](https://www.tensorflow.org/guide/data#applying_arbitrary_python_logic) for more details.

Detailed tutorial of data input from tensorflow: [https://www.tensorflow.org/guide/data](https://www.tensorflow.org/guide/data)

## Image loading 
In image segmentation or classification task, we have to load the images and convert it to tensors (2D or 3D matrix), with each dimension corresponding to width, height, color channels, and/or depth (in the case of 3D image, Z-stack). For example, if the input image is a grayscale Z-stack with 1024pixels in both width and height and 10 slices in Z, the resulting tensor will have a dimension of (1024,1024,10,1). If the input is a 3-channel 512x512 color image, the resulting tensor dimension will be (512,512,3).

Tensorflow could load images in jpeg, png, bmp, and gif format natively. However, the most commonly used tiff format in microscopy is not yet fully supported (only support 8-bit pixel format). For 16-bit tiff images, one can use the [tifffile](https://pypi.org/project/tifffile/) package for loading.

Another way to circumvent the file format compatibility problem is to preprocess images and resave them in suitable formats beforehand. For example, use an ImageJ macro to batch load 16-bit tiff images and resave them in png format.

## Text parsing
Apart from image segmentation task where the target labels are images, other tasks have classes(text string), or numbers as target labels. For example, if we have 2 different class labels (a and b) and each image is associated with one of the 2 labels. One common way to structure the data is to put images in sub-directories corresponding to their label:
```
...class_a/
  ......a_image_1.jpg
  ......a_image_2.jpg
...class_b/
  ......b_image_1.jpg
  ......b_image_2.jpg
```
Such that we can directly use Keras's high level API to load images and corresponding labels as tensorflow Dataset which can be easily fed into the model training process. See this [tutorial](https://www.tensorflow.org/tutorials/load_data/images) for more details. 

If you have complicated labels relationships to each images, the above method might not be feasible. For example, there are multiple labels per image, or each image has a continuous score instead of discrete label. Although not very elegant, one possibility is to write those informations in the image filename and parse them into corresponding labels while loading data. A more adapted solution is to use the TFRecord format, so that different data type can be stored together with images and also divided into suitable chunks for better CPU loading performance. 
See [TFRecrod tutorial](https://www.tensorflow.org/tutorials/load_data/tfrecord) 

# Image preprocessing
## resizing

## scaling

## augmentation


# Performance optimization
Data/Image loading from harddisk is using CPU. If the pipeline was not optimized, GPU might be idling for data input. Prefetching 
(preload data for next batches while GPU is doing calculation), adjust the number of multiprocessing worker, or moving some preprocessing steps to GPU could balancing loads between CPU and GPU and thus largely improve the overall execution time.