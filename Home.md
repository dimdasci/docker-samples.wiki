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

## AWS ECS

The actions below are based on Docker's manual [Deploying Docker containers on ECS](https://docs.docker.com/cloud/ecs-integration/).

We will use docker-compose.yml from https://github.com/dimdasci/docker-samples/tree/main/postgres. 

1. Run `docker context create ecs dimecscontext` to create an ECS context with existing AWS profile (default with Admnistrator user)
1. Check if context was created with `docker context ls`
1. Switch content to the created one by `docker context use dimecscontext`
1. Then run `docker compose up` to convert docker-compose.yml into CloudFormation format and launch containers over ECS.
1. Now we can check status at CloudFormation.
1. After containers were launched we can get public IP at EC2 console / Load Balancing / Load Balancers / DNS name
1. We can access Metabase by the balancer URI and port 3000.
1. Persistent storage was created at EFS as postgres_db_volume.
1. Now we stop and remove containers with `docker compose down` command. This command deleted everything but EFS volume.
1. Now run containers once again with `docker compose up`.
1. New Load Balancer was created so we got a new URI to launch service.
1. And the Metabase started with saved configuration. So the data persists.


 