
Docker builds images automatically by reading the instructions from a Dockerfile -- a text file that contains all commands, in order, needed to build a given image.

Every line in a dockerfile will create a layer. Layers are intermediate images, if you make a change to your Dockerfile, docker will build only the layer that was changed and the ones after that.

The image defined by your Dockerfile should generate containers that are as ephemeral as possible. By “ephemeral”, we mean that the container can be stopped and destroyed, then rebuilt and replaced with an absolute minimum set up and configuration.

Dockerfile is structure with:

```
INSTRUCTION arguments
```

The instruction is not case-sensitive. However, convention is for them to be UPPERCASE to distinguish them from arguments more easily.

|INSTRUCTION| argument | Overview |
|-----------|----------|----------|
|`FROM`|*image* |base image foi the build |
|`MAINTAINER`|*e-mail* |name of the maintainer |
| `COPY`| *path dest* | copy *path* from the context into *dest* inside the container|
|`ADD` | *src dst* | same as copy + accepts http urls + untar archives |
|`RUN` | *args....* | run a command inside the container |
|`USER` | *name* | set the default username |
|`WORKDIR`| *path* | set the dafault working directory |
|`CMD` | *args...* | set the default command |
|`ENV` | *name value* | set an environment variable |
| `ENTRYPOINT`| *command param1 param2* | configures a container that will run as an executable |
|`EXPOSE` | *port* | documents wich ports are the container listening to |
|`VOLUME`| *path* | creates a mount point for externally mounted volumes or other containers |
|`STOPSIGNAL` | *signal* | sets the system call signal that will be sent to the container to exit |
|`SHELL` | *["executable", "parameters"]* |  allows the default shell used for the shell form of commands to be overridden |
|`HEALTCHECK`| *[OPTIONS] CMD command* | tells docker how to test a container to check that it is still working |

### ENTRYPOINT

The best use for `ENTRYPONT` is to set the image's main command, allowing that image to be run as thought it was that command (and then use CMD as the default flags).

### CMD and ENTRYPOINT

Both `CMD` and `ENTRYPOINT` instructions define what command gets executed when running a container. There are few rules that describe ther co-operation.

* Dockerfile should specify at least one of `CMD` or `ENTRYPOINT` commands
* `ENTRYPOINT` should be defined when using the container as an executable
* `CMD` should be used as a way of defining default arguments for an `ENTRYPOINT` command or for executing an ad-hoc command in a container
* `CMD`will be overridden when running the container with alternative arguments
