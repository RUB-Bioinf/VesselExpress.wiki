# Running the Pipeline

This page will give you a detailed guide on how to download and run the pipeline.

## Testing the Pipeline on Example Data

Regardless of the method you choose on running the Pipeline, you may want to download example data.
You can read up on downloading example data in this wiki page: https://github.com/RUB-Bioinf/LightSheetBrainVesselSkeletonization/wiki/Example-Data

## Needed libraries and software:

To run the pipeline please follow the instructions below:
* install Miniconda following the [installation instructions](https://conda.io/projects/conda/en/latest/user-guide/install/index.html)
* install Snakemake following the [installation instructions](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html)
or use the runtime environment from the Envs folder which has Snakemake installed.

# The Pipeline and your OS

Depending on your operating system, you may need to take different steps when running the pipeline.
Read up on the differences in the articles below.

## Linux

In a terminal navigate to the project's root folder and type
```
snakemake --use-conda --cores all
```

Different parameters can be set by using the command line option '--config' or by changing the parameters in the
config.json file. A full description of command line arguments for Snakemake can be found
[here](https://snakemake.readthedocs.io/en/v4.5.1/executable.html).
```
snakemake --config imgFolder='/path/to/images' --use-conda --cores all
```

## Windows

Instructions TBA