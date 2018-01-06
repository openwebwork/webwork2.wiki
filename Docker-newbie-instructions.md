Under construction by Mike Gage. 

This explanation is by and for newbies and may well be simplified, 
clarified, corrected in later editions. (Jan 5, 2018) 

I am running docker on the MacOS high sierra.
You need at least El Capitan in order to run Docker. 

All commands are from the command line
so you will need a terminal window. You will need some experience typing unix commands.

### Install Docker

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
mkdir  webwork_docker # (create a directory anywhere on your disk) 
cd webwork_docker # all your work will be in this directory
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

### Download and start up WeBWorK

#### Github and git activity

```
cd webwork_docker
ls  # it should be empty -- running the demo above left no trace in this directory
git clone https://github.com/openwebwork/webwork2  # grab the webwork2 repo

cd webwork2
git checkout -b develop origin/develop    # grab the "develop" branch of the webwork2 repo 
git branch                                # should show a "master" and "develop" branch with the develop branch highlighted.

git pull https://github.com/ubc/webwork2 docker  
```
This "pull" command will not be necessary after the docker pull request is merged. This pulls  the modifications from the "docker" PR (pull request) and merges them into the code you had already downloaded.
 
The operation may leave in an editor (vim) with a request that you ok the merge. Pressing the Escape key and then the two keys wq (write and quit) will approve the merge and put you out of the editor and back on the command line

You can use this same method to merge in another PR which you are testing

*Depending on how fast and how accurately you type these git commands will take 5 minutes or less.*

#### Docker commands

We are still in the webwork2 directory:
``` 
ls
```
If everything is successful this will show the usual webwork files but also the files   
`Dockerfile`, `docker-compose.yml` and `docker-entrypoint.sh`

Now while still in the `webwork2` directory type
```
docker-compose up 
```
You will now how to wait for a while.  The terminal window will scroll through lots of lines to 
let you know that something is running.  

Next time you will probably prefer to run
```
docker-compose up -d   # detaches the terminal so you don't see all the output
                                     # and so that you can quit the terminal without stopping the container.
```
You can see that it is installing a lot of things for the ubuntu version of the linux operating system.
Eventually it installs TeX and Apache, various CPAN modules (you'll see a lot of 
`Building and testing` lines) and then MathJax.  Then there are lines about creating the
mysql (dabase) application db_1 and finally the webwork application app_1.  Then the admin
course is created and finally the lines will pause with "WebworkWEbservice: webwork_directory is set to ..."

Don't close the terminal window since that will stop the container running the website.

Once the lines have stopped scrolling you can type
`http://localhost:8080/webwork2`  into your browser and you have a webwork site running.
The only course is "course administration" and it has login "admin" with password "admin".
You can login and add yourself as another admin in the admin course. (First add yourself as a student,
then promote yourself to admin.)  The library browser won't work -- it will give an error message about
missing fields.

In a **new** terminal window go to webwork-docker/webwork2. Don't close the first terminal window.

```
cd webwork-docker/webwork2
ls .data  # you'll see courses   and db   the directories for the database and for the courses for the website
          # it's wise not to touch the db directory but we can add (upload) archived courses to the courses directory and then unarchive them using the admin course in the browser
          # and then up
```




