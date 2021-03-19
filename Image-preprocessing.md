Most of the time you will not use the image directly without any preprocessing. Resizing (width, height) and scaling (pixel min, max value) are often required when using standard off-the-shelf models and pre-trained weight. For example, Xception expect input dimension of 299x299 with pixel value scaled between [-1,+1] while EfficientB0 expect 224x244 with pixel value between [0,+1]. 

## resizing
For microscopy images, original dimension is usually very large (e.g. 1024x1024). This is very resource demanding, and not commonly used in typical DL models. If you think your task don't require image details at single pixel scale and the spatial features are generally large, downsizing images would allows you train faster and spare some resources. 

In the task of segmentation where you want delineate object borders at single pixel precision (which is also quite rare, as human drawn borders would also have errors in several pixel range.) you can sample the original images as multiple smaller patches. It allows you use less resources to train your model and also augment your data amount (As original image could be resampled differently each time). For example, [stardist](https://github.com/stardist/stardist) used this method to resample arbitrary sized (minimum dimension>256) input image with fixed 256x256 patches.

## scaling (normalization)
In conventional image deep learning task such as imagenet and in many tutorials, the images are first normalized with dataset statistics (mean, std). For example, pixel values are first subtracted with dataset mean and then divided by dataset standard deviation. This is because in such task focusing on non-scientific images, the brightness/contrast (scene) is important for the model to understand the context of the images. However, in most microscopy images, the context is fixed and global (whole image) brightness/contrast usually don't have any meaning. In this situation, we are more interested in local variation of pixel values and it would better to use per image normalization (pixel values substract with image mean and divide by image std). 

Sometimes the image pixel values are highly skewed (e.g. a very few extra bright pixels) it might be useful to do some non-linear transformations (e.g. gamma correction) or cut-off those (potentially non-informative) extreme values.  

## augmentation
While there are built-in tf.image API's to perform basic augmentations like rotation and flip, there are also some handy libraries like Albumentations, imgaug... which give you more ready-made augmentation functions and control over the randomness. 

https://www.tensorflow.org/tutorials/images/data_augmentation

https://albumentations.ai/docs/examples/tensorflow-example/

# Performance optimization
Data/Image loading from harddisk is using CPU. If the pipeline was not optimized, GPU might be idling for data input. Prefetching 
(preload data for next batches while GPU is doing calculation), adjust the number of multiprocessing worker, or moving some preprocessing steps to GPU could balancing loads between CPU and GPU and thus largely improve the overall execution time.

See [tensorflow's guide on data performance](https://www.tensorflow.org/guide/data_performance)