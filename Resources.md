# Overview (please update this!)
There are CPU and GPU resources at SLAC, which you can access with your unix account. Largely there are 4 types of machines.
* Dedicated computing servers ... those machines you can log in and run (heavy) interactive jobs.
* Login/Submission servers ... gateway machines to be accessed via ssh but not for computing, could be for LSF batch job submission.
* LSF batch system ... many computing servers put together to which you can submit your jobs.
* Bullet cluster ... a small scale HPC system with distributed filesystem.

## Dedicated neutrino servers
Most (if not all) computing by our group at SLAC is for machine learning research using GPUs. We have 2 dedicated servers and 1 shared server. **You can log into these machines directly** (no ssh gateway needed) and run interactive jobs.
* **nu-gpu01.slac.stanford.edu**
    * x4 NVIDIA GV100 (32GB) GPUs, 3.5TB SSD space under `/scratch`, 20TB GPFS mount point under `/gpfs/slac/staas/fs1/g/neutrino`
    * Store files with _very_ frequent access under `/scratch` (e.g. train data set), and others under `/gpfs` (e.g. network weights)
* **nu-gpu02.slac.stanford.edu**
    * Identical to nu-gpu01
    * x2 GPUs belong to someone else at SLAC but he never uses it so feel free to use all (till we get yelled at).
* **hep-gpu01.slac.stanford.edu**
    * x10 NVIDIA GTX 1080Ti (11GB) GPUs, 3.5TB SSD space under `/scratch`, 20TB GPFS mount point under  `/gpfs/slac/staas/fs1/g/neutrino`
    * Store files with _very_ frequent access under `/scratch` (e.g. train data set), and others under `/gpfs` (e.g. network weights)
    * x5 GPUs belong to ATLAS group. Have not yet established a gentleman/lady's policy of sharing.

You can access above machines via ssh with your unix user name. All machines have **singularity** installed, and you can deploy your container image to enjoy your computing! If you need a help on singularity, [see here](https://github.com/DeepLearnPhysics/playground-singularity/wiki).

### Permission issues (do this first!)
AFAIK, when you log into an interactive node with slac.stanford.edu domains, you have to run `kinit` and `aklog` (in respective order) to be able to actually execute your **write** permission in your AFS space which includes your `$HOME` directory. To be extra clear, without those commands, even if you have a write permission to a file or a directory, you cannot execute your permission. **This becomes a problem when you use a GPU** because some part of CUDA requires you to have write permission in your `$HOME` directory.

Your Kerberos credential (what you obtain by executing `kinit`) expires in 24 hours by default. So you either have to extend this time limit or perform `kinit` and `aklog` every 24 hours.

## Login/Submission servers
A generic gateway for all SLAC users is centos7.slac.stanford.edu (as far as I know). This is also a server from which you can issue LSF commands to monitor/submit your batch jobs.

## LSF batch resource
LSF batch system is a (pretty crappy) IBM job scheduler system, and it makes many server machines available to your computing. How to use it is detailed in [here](https://github.com/NuSLAC/ComputingCookbook/wiki/Resources).

## Bullet cluster
I have no freaking idea. Leon can maybe help us...