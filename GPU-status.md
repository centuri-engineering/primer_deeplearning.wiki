## Check GPU availability in python
Once you have tensorflow-gpu installed, you might want to check whether your python environment actually sees your GPU and how many GPUs are available. I use this simple code snippet to check GPU availability
`python -c "from tensorflow.python.client import device_lib;device_lib.list_local_devices()"`


## nvtop
It is always useful to check whether you're actually make use of your GPU, and its currently loading. 
While the `nvidia-smi` command only gives you a snapshot status of GPU. There is a very handy package [nvtop](https://github.com/Syllo/nvtop) which plots the real-time GPU usage similar to the htop (for CPU usage) command.
It can be easily installed via: (ubuntu)
`sudo apt install nvtop`

## tensorboard profile
From TF2.x, you can easily profile your device resource usage using the tensorboard callbacks by passing a non-zero number to the profile_batch argument:
`tensorboard_cb = keras.callbacks.TensorBoard(log_dir=logdir,profile_batch=0)`
See [here](https://www.tensorflow.org/tensorboard/tensorboard_profiling_keras) for more details


## Why monitor GPU usage?
Sometimes GPU might be unavailable due to incorrect library installation, or you might want to optimize your model training performance by checking the GPU utilization over time. 
If you see your GPU usage only peaked at a given frequency and spaced by large period of low usage, you're probably bottlenecked by CPU (dataloading, preprocessing....) as your GPU are idling most of the time. Optimizing your data input pipeline (so that data loading by CPU and calculation on GPU could be optimally overlapped), or move preprocessing operations to GPU might increase your GPU usage, hence your training speed. 

See tensorflow's [guide](https://www.tensorflow.org/guide/data_performance) of optimizing performance