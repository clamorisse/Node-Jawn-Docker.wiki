# Welcome to the Node-Jawn-Docker wiki!

The basic idea to create a docker container for the project [Jawn](https://github.com/CfABrigadePhiladelphia/jawn) is to maintain a reliable and reproducible environment to work the code contributions of all members.

## How to run a docker container in your personal computer?

First we have to understand that docker only runs in Linux. Therefore your computer needs to either 1) have a Linux base OS (e.g. Ubuntu) or 2) be capable to run some sort of virtual machine. For windows the instructions to run a virtual machine. Here are the instructions on how to set install Docker in [Windows](https://docs.docker.com/engine/installation/windows/) and in [Mac](https://docs.docker.com/engine/installation/mac/).

Test your environment to run docker using:
`docker run hello-world`

If you want, you can play around creating other fun containers like in these simple examples: [Docker playground](https://docs.docker.com/engine/userguide/containers/dockerizing/)

## How it works?

Every Docker container is created from an image stored in the Docker hub repository. This images are called by running a Dockerfile where you can further customize the image. When the Dockerfile is absent locally, and docker is run the image will be automatically searched at the remote repository, such is the case for:
`docker run -it ubuntu bash` where an interactive container with Ubuntu is created.

When a Dockerfile is present in the local working directory, an image is created by using first `docker build` and then `docker run`.

Read more documentation [here](https://docs.docker.com/engine/understanding-docker/) or just explore `docker --help`.

