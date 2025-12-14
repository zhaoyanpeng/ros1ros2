## Previously...

I described how to [build and install ROS1/2 on Ubuntu 22.04
(AMD)](https://gist.github.com/zhaoyanpeng/718bd874d7a44854b929b639c5cb2bdc). In this repo, I consolidate all installation steps into separate Dockerfiles, allowing for building containers and running ROS 1/2 in them. Note that the Dockerfiles are tailored for ARM architecture. If you are on AMD/x86\_64, remember to adapt the Dockerfiles and in particular, *ros1-noetic*, following the previous [post](https://gist.github.com/zhaoyanpeng/718bd874d7a44854b929b639c5cb2bdc). 

## Preparation

We will need a rootful Docker to run ROS in containers and share the host IP, so first, let us add the current non-root user into the docker group following the official [guide](https://docs.docker.com/engine/install/linux-postinstall/).

## Build and Run

### ROS1 on Ubuntu 20.04

#### Build
```
USER=$(whoami) ROS_STUDENT_IP=192.168.50.4 docker compose -f cuda-noetic.yaml build
```
where `ROS_STUDENT_IP` is the IP of the machine that is directly connected to a robot for control.
#### Run
```bash
USER=$(whoami) ROS_STUDENT_IP=192.168.50.4 docker compose -f cuda-noetic.yaml up
```
after starting the container *noetic*, you can interact with it in a new terminal by running
```bash
docker exec -it noetic /bin/bash
# or
docker attach noetic
```
💡 Tip: Use `docker exec` for multiple simultaneous shells; `docker attach` attaches to the first terminal session.

#### ROS1 and ROS2 on Ubuntu 22.04

Check the corresponding Dockerfiles (`ros2-humble`, `ros1-noetic`, and `ros1-bridge`) for instructions, and follow the same **build → run → attach** workflow as above.
