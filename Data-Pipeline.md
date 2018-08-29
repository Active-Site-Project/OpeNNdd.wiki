# Data Pipeline
#### Table of Contents
1. [Molecular Mechanics Dataset](#molecular-mechanics-dataset)
2. [Quantum Mechanics Dataset](#quantum-mechanics-dataset)
3. [Pipeline](#pipeline)

## Molecular Mechanics Dataset:
*  As a primer to training a neural network on quantum mechanical calculations (i.e. while the QM data is generated on the Cori supercomputer at Lawrence Berkeley National Lab), our team has been using interaction energies generated using molecular mechanics.
* Currently training a model to assess efficacy against SARS (Severe Acute Respiratory Syndrome)
* There exist plans to create more machine learning models for a wide variety of different viral enzymes in the future.
* Dataset consists of 27,912 molecules that have been docked to SARS-3CL protease.
* Each molecule is docked to the protease active site in approximately 100 unique poses using Smina.
* Total database size: ~2,791,200 members

[Back to Top](#data-pipeline)

## Quantum Mechanics Dataset:
* Identical to the Molecular Mechanics dataset, but makes use of quantum
mechanical calculations to calculate interaction energies.
* Docking poses are still generated using Smina, but the interaction
energies are calculated using Q-Chem.

[Back to Top](#data-pipeline)

## Pipeline:
* After data is generated using appropriate software, each molecule is saved
as an SDF file. The SDF file is parsed to determine the elements and atom
positions that are unique to a respective molecule in a given pose. The
ligand’s interaction energy is also read from the SDF file.
* Based on the element type in a parsed SDF file, a spherical electron cloud is
generated for each element (based on the van der Waals radii of the
elements).
* The molecule atom coordinates and electron cloud coordinates are then
voxelized into a 3D image which is then added to a cached 3D image with a
fixed active site.
* Data dimensions: 72x72x72x6
  * Each voxel in the 3D image has a resolution of 0.5 cubic Angstroms
  * Total input space covers a 36 cubic Angstrom space
* Each channel represents the electron counts of six different elements
(N,H,O,C,F,S) in a given voxel.
* This 3D image is then placed into an HDF5 file. Because compressing and
storing the images takes a long time we parallelized this process and
currently have 511 externally linked HDF5 files.
* The 3D images are extracted in batches from this linked HDF5 dataset and
fed into our convolutional neural network.

[Back to Top](#data-pipeline)