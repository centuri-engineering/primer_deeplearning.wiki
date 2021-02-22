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

# Data preprocessing
## parsing

## scaling

## resizing

## augmentation


# Performance optimization
Data/Image loading from harddisk is using CPU. If the pipeline was not optimized, GPU might be idling for data input. Prefetching 
(preload data for next batches while GPU is doing calculation), adjust the number of multiprocessing worker, or moving some preprocessing steps to GPU could balancing loads between CPU and GPU and thus largely improve the overall execution time.