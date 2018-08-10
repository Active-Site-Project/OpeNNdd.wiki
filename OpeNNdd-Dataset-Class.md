# Using the OpeNNdd Dataset Class

#### Table of Contents
1. [Class Initialization Example and Parameter Descriptions](#class-initialization-example-and-parameter-descriptions)
2. [Important Class Variables](#important-class-variables)
3. [Relevant Class Functions](#relevant-class-functions)

## Class Initialization Example and Parameter Descriptions:
``` python
from opeNNdd_dataset import OpeNNdd_Dataset

dataset = OpeNNdd_Dataset(hdf5_file='/path/to/data', batch_size=25
                          db_mode='ru', id=123456)
```
`hdf5_file` - (String) Path to HDF5 File containing ligands and energies.

`batch_size` - (Integer) Size of mini-batches for for training.

`db_mode` - (String) Specifies internal structure of HDF5 database.

* su - Set Unlinked: Single HDF5 file with pre-defined partitions for training, validation, and testing.
* ru - Randomize Unlinked: Single file with no defined partitions (in which case program randomly will split the dataset 70/10/20)
* l - Linked: HDF5 file that externally links multiple smaller HDF5 files. Currently there is no support for predefined partitioning of linked HDF5 files. The advantage of using a linked dataset is that it is possible to parallelize the voxelization process.
If dataset has pre-defined partitions, partitions should be called 'train_ligands','train_labels','val_ligands','val_labels','test_ligands', 'test_labels'

`id` - (Integer) six digit identifier or 99999 for the provided dataset. The id is used as the seed for the first shuffling of the dataset. When a non-partitioned dataset is used (only ligands and labels sets in h5 file), the id is used to recover exactly which ligands were used for train/val/test because shuffling with same seed will give same results.

* 99999 - Default when no id provided. Thus, will always be same shuffle on a particular dataset.
* Six digit - Id is related to a model. Six digit ids are used for models and if we want we can also relate them to a dataset and recover indices used to train/test/validate a particular model.

[Back to Top](#using-the-openndd-dataset-class)

## Important Class Variables
`train_split` - Percentage of the dataset to be used for training when `mode='ru'`.

`val_split` - Percentage of the dataset to be used for validation when `mode='ru'`.

`test_split` - Percentage of the dataset to be used for testing when `mode='ru'`.

`grid_dim` - Cubic dimensions of the 'ligands' dataset,\
eg. ligands shape = (numOfLigands, grid_dim, grid_dim, grid_dim, channels)


`classes` - Number of classifications for this dataset,\
eg. labels shape = (numOfLigands, classes)

`channels` - Number of channels of information used in data representation,\
eg. ligands shape = (numOfLigands, grid_dim, grid_dim, grid_dim, channels)

[Back to Top](#using-the-openndd-dataset-class)

## Relevant Class Functions
`next_train_batch()` - Return batch_size amount of ligands, labels, and filenames for the training set.

`next_val_batch()` - Return batch_size amount of ligands, labels, and filenames for the validation set.

`next_test_batch()` - Return batch_size amount of ligands, labels, and filenames for the testing set.

[Back to Top](#using-the-openndd-dataset-class)
  