# Using the OpeNNdd Model Class

#### Table of Contents
1. [Class Initialization Example and Parameter Descriptions](#class-initialization-example-and-parameter-descriptions)
2. [Important Class Variables](#important-class-variables)
3. [Relevant Class Functions](#relevant-class-functions)

## Class Initialization Example and Parameter Descriptions:

``` python
import tensorflow as tf
from opeNNdd_model import OpeNNdd_Model

model =  OpeNNdd_Model(hdf5_file=path/to/data, batch_size=25, conv_layers=[32,64], 
                       conv_kernels=[5,5], fire_layers=[], pool_layers=[2,2], 
                       dropout_layers=[0.4], fc_layers=[128,1], 
                       loss_function=tf.losses.mean_squared_error,
                       optimizer=tf.train.AdamOptimizer(1e-4), ordering='CPCPDHH',
                       storage_folder=MODEL_STORAGE_DIR, gpu_mode=True, db_mode='ru', id=None)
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
* If dataset has pre-defined partitions, partitions should be called 'train_ligands','train_labels','val_ligands','val_labels','test_ligands', 'test_labels'

`id` - (Integer or Nonetype) Six-digit identifier for neural network. If class object is declared with an id, the model class will look for the model in the provided `storage_folder` and attempt to restore it.
* Useful for testing or continuing to train an already existing model.

[Back to Top](#using-the-openndd-model-class)

## Important Class Variables
`(model_name).db` - OpeNNdd_Dataset object
* Allows user to access all variables specified in the OpeNNdd_Dataset (batch size, voxel grid dimensions, number of channels, number of data members, etc.)
* (model_name).db.(var_name)

`(model_name).id` - Numerical Identifier for declared model.
* If dataset is not pre-partitioned, do not change this after declaring the model as the initial shuffling of the dataset is based on the id.

`(model_name).stop_threshold` - If the validation accuracy is not improving, this variable specifies the number of epochs that the model should continue to train (without saving the model) before stopping.
* Variable is used for Early Stopping Regularization.
* Anecdotally, values between 5 and 10 epochs seem to work well.

`(model_name).test_r_squared` - Coefficient of determination across a test set/partition. (No units)

`(model_name).test_mse_arr` - Average mean squared error over the testing set. (Units: K<sub>d</sub><sup>2</sup>)

`(model_name).test_rmse_arr` - Average root mean squared error over the testing set. (Units: K<sub>d</sub>)

`(model_name).test_mape_arr` - Average mean absolute percentage error over the testing set. (Units: %)

[Back to Top](#using-the-openndd-model-class)

## Relevant Class Functions
`(model_name).build_network()`
* Summary - Initializes global tensorflow variables in an ordered dictionary based on the parameters the class object was declared with. If training a new model, writes model architecture to a file called `metrics.txt` located in `storage_folder/logs/(model id)/metrics/`
* Inputs - None
* Outputs - None

`(model_name).train()`
* Summary - Trains and validates the model on a specified HDF5 database with a supported internal structure.
  * Employs Early Stopping Regularization - Function contains a local variable that is reset to 0 every time the model's validation mean squared error (mse) improves, and increments by 1 when the validation mse does not improve.
  * If the local variable becomes larger than `stop_threshold`, training stops and final metrics are recorded.
  * Model only saves when validation accuracy improves to prevent overfitting. 
  * Training metrics are saved to `storage_folder/logs/(model_id)/metrics/val/`.
  * Certain graphs are also saved to this directory every 5 epochs in case an error occurs during training.

`(model_name).test()`
* Summary - Tests the model on a specified HDF5 database with a supported internal structure.
  * Feeds all of the data in the test set through the network once and records error metrics to `storage_folder/logs/(model_id)/metrics/metrics.txt`.
  * Generates a scatterplot of the actual vs predicted values in `storage_folder/logs/(model_id)/metrics/test_graph/`
  * Generates a text file containing the SDF filenames in the test set with the associated actual and predicted interaction energy for analysis in `storage_folder/logs/(model_id)/`

[Back to Top](#using-the-openndd-model-class)
  
