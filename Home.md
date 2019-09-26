# Getting Started

## Installation

This repository contains scripts, called handlers, that automate the process of converting raw FASTQ sequences into BAM files, and finally to a finished VCF file.

To set up RNApipeline, open a terminal and type:

```shell
git clone https://github.com/mojaveazure/RNApipeline.git
```

If you don't have Git installed, you can go to [the repository on GitHub](https://github.com/mojaveazure/RNApipeline) and select `Download ZIP` on the right-hand side. No GitHub account is required for downloading through either method.

To see usage information about RNApipeline, go into the sequence handling directory

```shell
cd RNApipeline
```

and run:

```shell
./main.sh
```

## Computational Requirements

This repository has a heavy dependency on [GNU Parallel](http://www.gnu.org/software/parallel/); most of the handlers use GNU Parallel to speed the processing of multiple samples.
While this speeds processing, be aware that: **standard laptops, tablets, and desktop computers may not be appropriate**.
The handlers in the repository are most appropriate for use on supercomputers; this pipeline was designed for compute clusters oriented around the [Grid Engine](http://www.univa.com/).

## Dependency Requirements

MSI's resources make extensive use of a module system, in which software is installed and maintained by MSI and users can call upon modules as needed. These handlers are designed to call upon modules whenever possible, however some dependencies are only available through the Morrell Lab. To gain access to the Morrell Lab modules, please run the following command on the login host:
```shell
echo export MODULEPATH=/panfs/roc/groups/9/morrellp/public/Modules:'$MODULEPATH' >> ~/.bash_profile
```
Please check the [dependencies page](https://github.com/MorrellLAB/sequence_handling/wiki/Dependencies) to see which programs are necessary for each handler.

## Next Steps

Before beginning RNApipeline, make sure that your FastQ samples have been merged (if individual samples are split across multiple files) and renamed.
It will be much harder to merge and/or rename files later in the pipeline.


1. Install or locate the correct version of each of the [dependencies](https://github.com/MorrellLab/sequence_handling/wiki/Dependencies). (MSI users simply need to have access to all of the required modules.)
2. Create a list of your samples using [`sample_list_generator.sh`](https://github.com/MorrellLAB/sequence_handling/wiki/sample_list_generator.sh).
3. Fill out a [configuration](https://github.com/MorrellLAB/sequence_handling/wiki/Configuration) file for your project.
