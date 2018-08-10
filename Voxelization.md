# Voxelization

# Using the Voxelizer

#### Table of Contents
1. [Voxelizing the Protein](#voxelizing-the-protein-pdb)
2. [Voxelizing the Ligand Poses](#voxelizing-the-ligand-poses)
3. [Visualization](#tools-for-visualization)

## Voxelizing the Protein PDB:

``proteinCacher.py`` is used to voxelize the protein active-site. The protein data must be voxelized first before any ligand poses can be voxelized. The program has 4 system arguments. 

**Run:**
```bash
$ python3 proteinCacher.py outDirectory eDirectory poseFile outName
```

**System Arguments:**

* 'outDirectory' - Path to DIRECTORY to store the voxelized active-site hdf5 file

* 'eDirectory' - Path to DIRECTORY containing the electron electron clouds

* 'poseFile' - Complete path to active-site pdb FILE

* 'outName' - Output file name for hdf5 file (Do not include .h5)



**Dataset Formatting Within outName.hdf5:**

* 'activeCacheMatrix' - Dataset containing the voxelized protein matrix.

* 'activeCacheTransformations' - Dataset containing all of the transformations that were applied to protein.



[Back to Top](#using-the-voxelizer)

## Voxelizing the Ligand Poses
Prior to voxelizing poses, you must first be sure that the protein data was voxelized. 
Ligand poses are voxelized using ``voxelizer.py.``
``voxelizer.py.`` can be ran with or without parallelization. 


**Without parallelization run:**
```bash
$ python3 voxelizer.py posesPath activeSiteFilePath outputPath cloudPath 1
```

**With parallelization run:**
```bash
$ mpiexec -n numOfMpi python3 voxelizer.py posesPath activeSiteFilePath outputPath cloudPath mult
```

**NOTE:** When using parallelization an hdf5 file will be created for each MPI. Once all files are created, use ``masterLink.py`` to externally link all the files.

**System Arguments:**
* 'numOfMpi' - Number of parallel instances to be ran
* 'posesPath' - Path to DIRECTORY containing all poses
* 'activeSiteFilePath' - Path to FILE containing the voxelized protein active-site matrix
* 'outputPath' - Path to directory in which outputed hdf5s are to be stored
* 'cloudPath' - Path to directory containing the electron cloud files
* 'mult' - The number of sdf files to be voxelized in each MPI instance



[Back to Top](#using-the-voxelizer)

## Tools for Visualization
``voxelVisualizer.py`` can be used to make colored visualizations of the voxelized poses.

```bash
$ python3 voxelVisualizer.py voxFile index
```
**SYSTEM ARGUMENTS:**
* 'voxFile' - Complete path to FILE containing pose
* 'index' - Index of the pose within the hdf5


[Back to Top](#using-the-voxelizer)
  
