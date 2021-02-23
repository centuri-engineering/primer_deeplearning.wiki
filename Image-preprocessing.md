Most of the time you will not use the image directly without any preprocessing. Resizing (width, height) and scaling (pixel min, max value) are often required when using standard off-the-shelf models and pre-trained weight. For example, Xception expect input dimension of 299x299 with pixel value scaled between [-1,+1] while EfficientB0 expect 224x244 with pixel value between [0,+1]. 

## resizing
For microscopy images, original dimension is usually very large (e.g. 1024x1024). This is at one hand very resource demanding, and on the other hand not commonly used in typical DL models. 


## scaling

## augmentation


# Performance optimization
Data/Image loading from harddisk is using CPU. If the pipeline was not optimized, GPU might be idling for data input. Prefetching 
(preload data for next batches while GPU is doing calculation), adjust the number of multiprocessing worker, or moving some preprocessing steps to GPU could balancing loads between CPU and GPU and thus largely improve the overall execution time.