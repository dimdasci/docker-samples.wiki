This repo is a set of Docker Samples for Data Science projects.

# Jupyter Lab and Notebook

An easiest way to start with Jupiter Lab is to use one of the [official Jupyter Docker Stacks](https://jupyter-docker-stacks.readthedocs.io/en/latest/). 

Then we can launch container with attached current directory as a working volume. 

`docker run -it --rm -p 8888:8888 -v "${PWD}":/home/jovyan/work jupyter/scipy-notebook:python-3.10.5`

The downsize of this approach is unknown set of libraries available in the package. The size of the scipy image is 3.11 GB.

So we are developed a custom image based on python-3.9 

An example of building an image and running a container with it are following.

`docker build --build-arg REQUIREMENTS='requirements.txt' -t dimdasci/jupyter:light .`

`docker run -it --rm -p 8888:8888 -v "${PWD}":/home/dim/work dimdasci/jupyter:light`


# Postgres

- [Official image](https://hub.docker.com/_/postgres)
- [Docker compose example](https://github.com/asaikali/docker-compose-postgres)
- [Creating and filling a Postgres DB with Docker compose](https://levelup.gitconnected.com/creating-and-filling-a-postgres-db-with-docker-compose-e1607f6f882f) another example 
 
# Data Platform

- [Ссборка AIRFLOW + POSTGRESQL + METABASE](https://www.youtube.com/watch?v=rIC8p7xHT4E&t=481s)

# Cloud deployment

## YC
- https://cloud.yandex.ru/docs/cos/tutorials/vm-create-with-second-disk
- https://cloud.yandex.ru/docs/cos/tutorials/ig-with-containers
- https://www.youtube.com/watch?v=fCQ8ogMHSoo
 