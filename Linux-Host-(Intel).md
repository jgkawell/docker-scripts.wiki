## Setup

If you haven't already, go back and follow the prerequisite steps for [any Linux host](https://github.com/jgkawell/docker-scripts/wiki/Linux-Host-(Generic)) then come back here.

## Running the container

On Intel, the setup is handled completely by the `docker-compose` files. All you need to do is make sure to call the Intel files instead of the Nvidia ones:

```
docker-compose -f intel.docker-compose up
```
