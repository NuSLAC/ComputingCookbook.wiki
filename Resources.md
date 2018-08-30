# Overview (please update this!)
There are CPU and GPU resources at SLAC, which you can access with your unix account. Largely there are 4 types of machines.
* Dedicated computing servers ... those machines you can log in and run (heavy) interactive jobs.
* Login/Submission servers ... gateway machines to be accessed via ssh but not for computing, could be for LSF batch job submission.
* LSF batch system ... many computing servers put together to which you can submit your jobs.
* Bullet cluster ... a small scale HPC system with distributed filesystem.

## Dedicated neutrino servers
Most (if not all) computing by our group at SLAC is for machine learning research using GPUs. We have 2 dedicated servers and 1 shared server.
* **nu-gpu01.slac.stanford.edu**
    * x4 NVIDIA GV100 (32GB) GPUs, 3.5TB SSD space under /scratch, 20TB GPFS mount point under /gpfs/slac/staas/fs1/g/neutrino
* **nu-gpu02.slac.stanford.edu**
    * Identical to nu-gpu01
* **hep-gpu01.slac.stanford.edu**
    * x10 NVIDIA GTX 1080Ti (11GB) GPUs, 3.5TB SSD space under /scratch, 20TB GPFS mount point under /gpfs/slac/staas/fs1/g/neutrino

You can access above machines via ssh with your unix user name. All machines have **singularity** installed, and you can deploy your container image to enjoy your computing! If you need a help on singularity, [see here](https://github.com/DeepLearnPhysics/playground-singularity).

## Login/Submission servers

## LSF batch system
LSF batch system is a (pretty crappy) IBM job scheduler system. You can submit your jobs from cent7d.slac.stanford.edu node to which you can ssh from your local machine. 

## Bullet cluster
I have no freaking idea. Leon can maybe help us...