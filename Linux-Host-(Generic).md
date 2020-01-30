## Setup

You'll need to have Docker (`docker-ce`) installed on your Linux host machine. Follow the installation instruction [here](https://docs.docker.com/install/linux/docker-ce/ubuntu/).

Also make sure to walk through the post-installation instructions [here](https://docs.docker.com/install/linux/linux-postinstall/) specifically to add your user to the `docker` usergroup.

After installing the Docker engine, you'll also need to install `docker-compose`. This is very simple and can be done using the official docs [here](https://docs.docker.com/compose/install/).

Once that is installed, you should be able to simply follow the system specific instructions depending on whether you're running an Intel integrated GPU or an Nvidia dedicated GPU:

## System specific instructions

1) [Intel integrated GPU](https://github.com/jgkawell/docker-scripts/wiki/Linux-Host-(Intel))
2) [Nvidia dedicated GPU](https://github.com/jgkawell/docker-scripts/wiki/Linux-Host-(Nvidia))