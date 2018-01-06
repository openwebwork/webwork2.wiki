Under construction by Mike Gage. This explanation is by and for newbies and may well be simplified, 
clarified, corrected in later editions. (Jan 5, 2018) I am running docker on the MacOS high sierra.
You need at least El Capitan in order to run Docker. All commands are from the command line
so you will need a terminal window.

Install Docker on your computer. (There are versions for Mac, Windows and Linux)

[Docker download home](https://www.docker.com/get-docker) Get the community edition. (CE)

[Docker download versions](https://store.docker.com/search?type=edition&offering=community)

The setup of docker on the Mac is standard and quick. [Instructions](https://docs.docker.com/docker-for-mac/)

Test that it is installed with 
```
$ docker --version
Docker version 17.03.0-ce, build 60ccb22

$ docker-compose --version
docker-compose version 1.11.2, build dfed245

$ docker-machine --version
docker-machine version 0.10.0, build 76ed2a6

```
Do the "explore the application and run examples" section

```
mkdir  webwork-docker # (create a directory anywhere on your disk) 
cd webwork-docker # all your work will be in this directory
docker run -d -p 80:80 --name webserver nginx # start a local webserver
```
In a webbrowser type `http://localhost/` and return (see the [Instructions](https://docs.docker.com/docker-for-mac/) page above for expected response)

```
docker ps    # see what containers/images you have pulled from the cloud
docker stop webserver # stop the server
docker ps    # the container is stopped and therefore "hidden"
docker ps -a # includes all of the containers including ones that are stopped.
docker start webserver # restart the server
docker rm -f webserver # remove the webserver (the -f stands for "force" )

# the image which you downloaded from the cloud and from which the container was created is still on your machine
docker images
docker rmi nginx  # will remove the image completely
```
At this point you can read/skim the rest of the [Instructions](https://docs.docker.com/docker-for-mac/) page at your leisure. There are no changes that need to be made, but skimming to see what is available on this page can be helpful.

There is a second [getting started](https://docs.docker.com/get-started/) page that is useful to read in order to get oriented. For example it explains the difference between a container and an image
 but first let's actually set up a webwork installation using docker. 

