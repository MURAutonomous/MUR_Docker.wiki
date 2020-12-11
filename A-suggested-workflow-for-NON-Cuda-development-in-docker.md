This wiki page helps walk people through the task of setting up a docker system that can allow for development of most parts of the mur autonomous system with the exception of the parts that require nvidia gpus. This should work well on personal machines that can run docker, with no - or non standard graphics cards. If you are not specifically doing machine vision development and don't want to install ubuntu blah natively, this is the thing to read. 

### Install Docker 
First install docker for your system. You will need to make a docker account and possibly read through some of the documentation to gain some familiarity with the system. For our purposes, it will largely act as a virtual machine that we can use to develop in a standard environment. 

Install docker [here](https://docs.docker.com/get-docker/)

get the MUR driverless setup [here](https://hub.docker.com/r/murauto/mur_dev_stack)

get it by running the terminal command 
```$ docker pull murauto/mur_dev_stack```

### Now what? 
**Start Docker!** 
From the command line you should now be able to run the new docker image!
``` 
docker run \
    -v /tmp/.X11-unix/:/tmp/.X11-unix/:ro \
    -e DISPLAY=$(echo $DISPLAY) \
    --device=/dev/bus \
    -it \
    murauto/mur_dev_stack
```
this will create a docker container that you can use as a development environment. 

you can now see this docker container running by typing in 

```docker ps```

it comes with some default name you can change it using the rename command 
```
docker rename _____ mur_dev
```
fill in the blanks!

Here is what it looks like on my machine. 
```
odyssey:slam$ docker ps
CONTAINER ID   IMAGE          COMMAND       CREATED             STATUS          PORTS     NAMES
bad6df64c8d0   f5706da17012   "/bin/bash"   About an hour ago   Up 27 minutes             mur_dev
```
you can enter the terminal by using the command 

```
docker exec -it mur_dev bash
```
it'll look like this - sorta
```
odyssey:ws$ docker exec -it mur_dev bash
root@bad6df64c8d0:/usr/local# 
```
Now you can setup your workspace! 
### Set up git inside the container
Although the autonomous MUR driverless code is open source, the code is write protected and you will need to use your own git account in order to push. We are going to set up git command line access, this will make your life much easier in the future. 

setup access keys by following this tutorial 
[here it is!](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

Now that this is done you should create a ros workspace as usual by first cd-ing to a directory of your choice, then doing the following commands. 

```$mkdir ws ``` or similar

``` cd ws```

```mkdir src```

```catkin build```
now clone andrew's handy init repo 

``` $ git clone git@github.com:MURDriverless/mursim_init.git```
and run the following command to set up the entire autonomous workspaces and dependencies 

``` chmod +x ./mursim_init/mur_init/mur_init.sh```
then run the bash script

``` ./mursim_init/mur_init/mur_init.sh```

After this is done you should be able to build with `catkin build` no problem and then run the slow lap demo. 

To run the slow lap demo first source as usual with ROs 
```source devel/setup.bash ```
then run 
``` roslaunch mursim_gazebo slow_lap.launch ```

viola!

to exit the container simply type ` exit` into the bash and run 

```docker start mur_dev -i ``` to restart the container if it stopped (check for running containers by `docker ps`) 