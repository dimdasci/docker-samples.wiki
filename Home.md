This repo is a set of Docker Samples for Data Science projects.

# Jupyter Lab and Notebook

An easiest way to start with Jupiter Lab is to use one of the [official Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/en/latest/). 

Then we can launch container with attached current directory as a working volume. 

`docker run -it --rm -p 8888:8888 -v "${PWD}":/home/jovyan/work jupyter/scipy-notebook:python-3.10.5`

The downsize of this approach is unknown set of libraries available in the package. The size of the scipy image is 3.11 GB.


This image provides a container with slim python and jupyter notebook installed. Local working directory is mounted to the container to provide local development.

# Jupyter Lab

This image provides a container with slim python and jupyter lab installed. Local working directory is mounted to the container to provide local development.


