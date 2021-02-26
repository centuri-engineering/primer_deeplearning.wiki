Most of the time you will not use the image directly without any preprocessing. Resizing (width, height) and scaling (pixel min, max value) are often required when using standard off-the-shelf models and pre-trained weight. For example, Xception expect input dimension of 299x299 with pixel value scaled between [-1,+1] while EfficientB0 expect 224x244 with pixel value between [0,+1]. 

## resizing
For microscopy images, original dimension is usually very large (e.g. 1024x1024). This is very resource demanding, and not commonly used in typical DL models. If you think your task don't require image details at single pixel scale and the spatial features are generally large, downsizing images would allows you train faster and spare some resources. 

In the task of segmentation where you want delineate object borders at single pixel precision (which is also quite rare, as human drawn borders would also have errors in several pixel range.) you can sample the original images as multiple smaller patches. It allows you use less resources to train your model and also augment your data amount (As original image could be resampled differently each time). 


## scaling

## augmentation


# Performance optimization
Data/Image loading from harddisk is using CPU. If the pipeline was not optimized, GPU might be idling for data input. Prefetching 
(preload data for next batches while GPU is doing calculation), adjust the number of multiprocessing worker, or moving some preprocessing steps to GPU could balancing loads between CPU and GPU and thus largely improve the overall execution time.