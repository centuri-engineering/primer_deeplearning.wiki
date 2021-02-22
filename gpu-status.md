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


why monitor GPU usage?
Sometimes you