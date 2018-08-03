-- by Mike Gage   

The docker files for webwork were constructed by Pan Luo (@xcompass) at UBC.  Thanks Pan!!

This explanation is by and for newbies and may well be simplified, 
clarified, corrected in later editions. (Jan 6, 2018, July 21, 2018) 

The purpose of using docker is to allow nearly everyone who has worked with webwork using the command line to  download and test new patches or pull requests to WeBWorK.  The initial setup takes a bit more than an hour. After that you can pull a new experimental version of WeBWorK in five minutes for review without interfering with any of the existing work on the computer. Faster testing will allow us to proceed more quickly with new WeBWorK features.

-----------------------------------------------

I am running docker on the MacOS high sierra. You need at least El Capitan MacOS in order to run Docker. 
Docker has been successfully installed on linux machines. 

Docker is available for Windows machines as well.  However Docker for Windows activates Hyper-V during its installation which disables VirtualBox and other VM's.  In order to run VirtualBox again you have to disable Hyper-V. To do so: uncheck Hyper-V in 
 Control Panel -> Programs -> Programs and Features -> Turn Windows features on or off.  Then reboot. 

Please report on your experiences. This wiki is versioned so 
don't worry about making mistakes -- we can always restore an older version.

All commands are issued from the command line so you will need a terminal window. You will need some experience typing unix commands in order to follow these instructions.

### Install Docker

Install Docker on your computer. (There are versions for Mac, Windows and Linux)

[Docker download home](https://www.docker.com/community-edition) Get the community edition. (CE)

[Docker download versions](https://store.docker.com/search?type=edition&offering=community)

The setup of docker on the Mac is standard and quick, see the [Mac Instructions](https://docs.docker.com/docker-for-mac/).
For Windows see the [Windows Instructions](https://docs.docker.com/docker-for-windows/). 

Test that it is installed with 
```
$ docker --version
Docker version 17.03.0-ce, build 60ccb22

$ docker-compose --version
docker-compose version 1.11.2, build dfed245

$ docker-machine --version
docker-machine version 0.10.0, build 76ed2a6

```
### Do the "explore the application and run examples" section

```
mkdir  webwork_docker # (create a directory anywhere on your disk) 
cd webwork_docker # all your work will be in this directory
docker run -d -p 80:80 --name webserver nginx # start a local webserver
```
In a web browser type `http://localhost/` and return (see the [Mac Instructions](https://docs.docker.com/docker-for-mac/), [Windows Instructions](https://docs.docker.com/docker-for-windows/), pages above for expected response). 

```
docker ps    # see what containers are running, the first column is container ID

docker logs CONTAINER_ID # print log/stdout of the container with CONTAINER_ID

docker stop webserver # stop the server

docker ps    # no container is running (stopped) and therefore "hidden"

docker ps -a # includes all of the containers including ones that are stopped.

docker start webserver # restart the server

docker rm -f webserver # remove the webserver (the -f stands for "force" )

# the image which you downloaded from the cloud and from which the container was created is still on your machine

docker images

docker rmi nginx  # will remove the image completely
```
At this point you can read/skim the rest of the [Mac Instructions](https://docs.docker.com/docker-for-mac/), [Windows Instructions](https://docs.docker.com/docker-for-windows/), etc pages at your leisure. There are no changes that need to be made, but skimming to see what is available on this page can be helpful.

There is a second [getting started](https://docs.docker.com/get-started/) page that is useful to read in order to get oriented. For example it explains the difference between a container and an image
but first let's actually set up a webwork installation using docker. 

### Download and start up WeBWorK

#### Github and git activity

```
cd webwork_docker
ls  # it should be empty -- running the demo above left no trace in this directory
git clone https://github.com/openwebwork/webwork2  # grab the webwork2 repo
git clone https://github.com/openwebwork/pg        # grab the pg repo

cd webwork2
git checkout -b rel-2.14 origin/rel-ww2.14    # grab the "2.14" branch of the webwork2 repo 
                                     (the master version -2.13 will also work but will be missing R)
                                     (you can test out the develop version also, but we're adding capabilities 
                                      using extended characters (Chinese, Hebrew, etc.) so sometimes things    
                                      might be weird until we get it all sorted out.)
git branch                            # should show a "master" and "rel-2.14" branch with the rel-2.14 branch highlighted.
``` 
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
You will now have to wait for a while.  The terminal window will scroll through lots of lines to 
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

*This next section will take about 20 minutes. The download takes about 10 minutes and another 10 minutes of playing around *

### Running OPL-update

This won't be necessary in future versions -- it will get done automatically but for now.

In your second terminal window (in directory webwork-docker/webwork2) type

`docker-compose down`

If you go back to your first window you will see that the build process has exited and your browser
can no longer access the webwork site.

In the first window type 

`docker-compose up -d`

Notice that things are much quicker this time as the images are already built. And the webserver has started up right where you left off.

Close the first terminal window. And check that the website is still running. (This is what the -d accomplished.)

In the second terminal (webwork-docker/webwork2 directory) type 
```
docker container ls  # (or docker ps) and observer that there are two containers powering the website: webwork and mariadb(Mysql)

```
Observe the container id for webwork.  Some commands will require at least the first 4 or 5 characters of that WeBWorK_id to identify the container. Sometimes the name "webwork" alone will work.

type
 
```
docker container exec -it WeBWorK_id bash
     root@WeBWorK_id:/opt/webwork#
```
A terminal window has just been opened inside the "remote" machine at the directory `/opt/webwork`. 

```
cd webwork2/bin
./OPL-update
```
and go get a cup of coffee while the database for the OPL tags are created. 
You will get some reassuring lines about how many problems have been processed 
but there are 35K of them so this process takes a while.

When it's finally done type 
`exit` and you will close the terminal window "connection" to the container (the remote machine)

-----------------

*This takes about an hour from beginning the git downloads to this point. A good twenty minutes
of that was waiting for the OPL-update script to populate the database with the problem tags.*

-------------------
Anything that you would do by logging in to your local webwork server on the command line
you can do by "logging" in to the container using:

`docker container exec -it WeBWorK_id bash`

You can get the WeBWorK_id string using either `docker ps` or `docker container ls`. They both work.

If you have a copy of an archived course that you've downloaded from your usual webwork site (a .gz file)
we can place that in the container as follows.

In webwork-docker/webwork2
```
docker-compose down
cp ../path/to/course/archive .data/courses   
ls .data/courses # just to make sure the course is there
ls .data         # should have courses and db 
docker-compose up
```
Check the webbrowser and the admin course. You should be able to "unarchive" your course using 
the "unarchive" tab.  If it is an old course you may have to "update courses" to fix the database
on the course you have imported. 

On the webbrowser open the library browser and make sure that it works. 
You can now add problems to your existing course or add 

Let's do one more thing so that it is easier to create new courses in your local website. 
There is currently no modelCourse in the local website. (This may be fixed in later updates
to the Dockerfile.)  One way we can fix that is this:

```
docker container exec -it webwork2_app_1 bash    # open a terminal into the container
# into the terminal prompt (root@..... #  type
ls          # should see toplevel files of webwork
cd courses
ls          # should see /admin course
ln -s ../webwork2/courses.dist/modelCourse/ modelCourse  # link to the modelCourse distributed in webwork2
```
Double check that you are running the versions of webwork and pg that you want. At the bash prompt 
(which you opened inside the Docker container) type:
```
cd pg
git branch -a          # if you are not seeing rel-2.14 and you want to use it
git branch -t rel-2.14 origin/rel-PG-2.14
git branch
git checkout rel-2.14
apachectl graceful # restarts the web server.
```


Now try adding a new course from the browser using the Course Administration webpage. You should see that you can build it using modelCourse as a template. (see Docker for newbies part 2 for adding daemon_course)


When you are done type `docker-compose down` and docker will stop using CPU's on  your computer.
It will still take up some disk memory space.  It can be restarted with `docker-compose up -d `.



That's enough for now.  Play with the webwork site you have created and go back to skimming
the [getting started](https://docs.docker.com/get-started/) to try to figure out what you have just 
done. We've only used the first two sections of that document -- there is more that you can do to 
create a "production site" that can handle many students. 

With what we have so far you DO NOT want to use this a production WeBWorK site -- this is a local installation
on your machine for you only. None of the databases are using passwords for example, so there is not muxh 
security if you start letting people do homework on a network connected to your computer.  

To repeat, the purpose of using docker (so far) is to allow nearly everyone who has worked with webwork using the command line to  download and test new patches or pull requests to WeBWorK.  Faster testing will allow us to proceed more quickly with new WeBWorK features. The UBC people are eventually planning to use docker on their production machines so that it is super simple to install WeBWorK.

<!--Also watch out, this installation temporary.  If you create a WeBWorK course in your local site it will stay around if you do docker-compose down, which just makes the container dormant. It will also stay around if you
quit the Docker app. If you remove the container however (a command with a "rm" in it) the site will disappear.  You could first save the course using the "archive" button in the FileManager in WeBWorK and download the archived file. (You could also do this for multiple courses from Course Administration course.) -->

All the persistent files (database and course files) are stored in `webwork-docker/webwork2/.data` directory. In order to do a completely clean uninstall of this "webwork in a box", remove the `.data` directory or `webwork-docker` directory.  
 









