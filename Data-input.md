Some recommendations on the data input pipeline
# Data Loading
## Load all data in memory
If your data is small enough to fit into memory, it might be the easiest way to handle data input. 


## Load data on the fly
In this scenario, a list of filepath is loaded first. During training runtime, a small fraction (batch) of files picked from the list will be read from harddisk. 

# Data preprocessing
## parsing

## scaling

## resizing

## augmentation


# Performance optimization
Data/Image loading from harddisk is using CPU. If the pipeline was not optimized, GPU might be idling for data input. Prefetching 
(preload data for next batches while GPU is doing calculation), adjust the number of multiprocessing worker, or moving some preprocessing steps to GPU could balancing loads between CPU and GPU and thus largely improve the overall execution time.