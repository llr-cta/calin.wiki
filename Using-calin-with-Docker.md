## Install *calin* using Docker

If you haven't already done so, install Docker on your machine and then install *calin* from DockerHub.

1. [Install Docker on your system](https://www.docker.com/products/docker), assuming you have the rights to do this. 
2. Get the *calin* image for Docker by running : `docker pull llrcta/calin`

## Example 1 : run the event simulator in a Python notebook

I have tested this on MacOS 10.11.6 with Docker 1.12.0-a, and under Ubuntu. In principle it should work under Windows also but I haven't been able to connect to the notebook (any help would be appreciated!).

1. Docker containers are basically light-weight virtual machines. To share data between the Docker container and your host system you need to share a directory with the container. If you wish to store the images produced by the simulation you should make a directory on your host system to store them, e.g.:

    ```mkdir ~/CTA```

2. Run the Python notebook server in Docker : 

    ```docker run --pid=host -t -i -p 127.0.0.1:8800:8888 -v ~/CTA:/CTA llrcta/calin:latest jupyter-notebook```

3. 