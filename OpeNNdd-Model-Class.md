# Using the OpeNNdd_Model Class

## Class Initialization Example and Parameter Descriptions:

``` python
model =  OpeNNdd_Model(hdf5_file=path/to/data, batch_size=25, conv_layers=[32,64], 
                       conv_kernels=[5,5], fire_layers=[], pool_layers=[2,2], 
                       dropout_layers=[0.4], fc_layers=[128,1], 
                       loss_function=tf.losses.mean_squared_error,
                       optimizer=tf.train.AdamOptimizer(1e-4), ordering='CPCPDHH',
                       storage_folder=MODEL_STORAGE_DIR, gpu_mode=True, db_mode='ru')
```
`hdf5_file` - (String) Path to HDF5 File containing ligands and interaction energies

`batch_size` - (Integer) Size of mini-batches for for training

`conv_layers` - (List of integers) Number of filters for each convolutional layer. 
* Each element in the `conv_layers` list denotes a new layer in the network.

`conv_kernels` - (List of integers) Kernel size of a cubic kernel for each layer. 
* Each element in this list corresponds to a layer in the `conv_layers` list at the same index.
* Ex: [3,5] will denote kernel sizes of shape: (3,3,3) and (5,5,5) for the first two convolutional layers of the network.

`fire_layers` - (List of integer lists) Parameters for a fire layer. 

* Example Instantiation of two fire layers: ``fire_layers = [[16,64,64],[32,128,128]]``

* Each fire layer is a three-element list where the first element is the number of filters in the "squeeze layer" and the second two elements denote the number of 1x1x1 and 3x3x3 filters to use in the "expand layer". For more information on fire layers and their use in deep learning, refer to the paper: [_SqueezeNet: AlexNet-level accuracy with 50x fewer parameters and <0.5MB model size_](https://arxiv.org/abs/1602.07360)

`pool_layers` - (List of integers) Specifies the size of a cubic pooling filter (currently supports average and max pooling).
* Ex: [2,2] will instantiate two pooling layers of shape (2,2,2). Currently the stride of a pooling layer is directly tied to it's shape.

`dropout_layers` - (List of floats between 0 and 1) Specifies the percentage of parameters to keep for dropout regularization.
* Declared as an independent layer and can be placed anywhere in the network (except for the output).

`fc_layers` - (List of integers) Number of nodes for each hidden layer.
 
`loss_function` - (Tensorflow function) Loss function for neural network (defaults to `tf.mean_squared_error`)

`optimizer` - (Tensorflow function) Optimizer function for neural network (defaults to `tf.train.AdamOptimizer(1e-4)`)

`ordering` - (String) Ordering of layers in the neural network (case insensitive). Number of characters in the ordering string must correspond exactly to declared layers from `conv_layers`, `pool_layers`, `fire_layers`, dropout_layers, fc_layers or an error will be thrown.
 * `C` - Convolutional Layer
 * `F` - Fire Layer
 * `P` - Max Pooling Layer
 * `A` - Average Pooling Layer
 * `D` - Dropout Regularization Layer
 * `H` - Hidden, Fully Connected Layer

`storage_folder` - (String) Path to model and model metrics folders.

`gpu_mode` - (Boolean) Specifies is training is to be conducted on CPUs or GPUs

`db_mode` - (String) Specifies internal structure of HDF5 database.
* `su` - Set Unlinked: Single HDF5 file with pre-defined partitions for training, validation, and testing.
* `ru` - Randomize Unlinked: Single file with no defined partitions (in which case program randomly will split the dataset 70/10/20) 
* `l` - Linked: HDF5 file that externally links multiple smaller HDF5 files. Currently there is no support for predefined partitioning of linked HDF5 files. The advantage of using a linked dataset is that it is possible to parallelize the voxelization process.

