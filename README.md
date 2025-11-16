# ros2-sandbox
Basic project with ROS image for training purposes

# Starting the devcontainer
After cloning the repository:
    -Start VScode
    -Show and Run Commands (CTRL+SHIFT+P)
    -Type:
        ```bash
        Dev Containers: Reopen in Container
        ```

The code will create container with the hf-ros2 image.

# Setting the DOCKER_GPU_PARAM
To set DOCKER_GPU_PARAM environment variable, run:
```bash
source ./scripts/set_GPU_param.sh
```
This will set DOCKER_GPU_PARAM to "--gpu=all" if the Nvidia is supported on your machine, and "--device=/dev/dri" otherwise.
