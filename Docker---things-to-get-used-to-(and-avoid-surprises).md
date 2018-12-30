## Docker containers and file persistence

Docker stores the code and data included when the "image" is created at a different (read-only) level from changes to data/code which occur in a running "container" unless those files are on **persistent storage**.

Changes which are **not** saved to persistent storage will disappear after a `docker-compose down`.
 * For example, if you access `bash` inside the running WeBWorK Docker container and then install a new package from Ubuntu, it will disappear after the next restart of the container. 
 * To get an additional package into the image, add additional lines in the `Dockerfile` near the bottom to add them into the static image of the container. (Putting them near the end will save time by avoiding rerunning the prior steps of the image build.)
 * If you want to add an SSL certificate into a Docker image, it would need to be added via either the `Dockerfile` (COPY command) or at run-time by inclusion from persistent storage.

At present, the default configuration for using WeBWorK inside Docker makes the following persistent:
* The data of the MariaDB mysql databases
  * originally in `webwork2/.data/db/` via bind mount, 
  * being moved to a named Docker volume so it will also work on Docker CE for Windows.
* The courses directory 
  * bind mounted from the host machine `webwork2/.data/courses`
* The `webwork2` code tree
  * bind mounted from the host machine `webwork2/` directory


It is possible to uncomment lines in `docker-compose.yml` so that 
  * the `pg` code will also be bind mounted
  * a PC hosted version of the OPL will be used instead of the one inside the static Docker image.

## Host PC access to the courses data
* Change into your `webwork2` subdirectory of you `webwork_docker` directory (wherever you put it).
* Change into the `.data/courses` subdirectory.
  * The  `.data`  directory name starts with a period, so will be hidden on Linux/Mac.
* **Warning:** some symbolic links may be to locations which exist **only** inside the Docker container.
Inside that is the courses subdirectory.

## Host PC access to the OPL
* By default the OPL is installed only internally inside the Docker image, so you need to use a command shell running inside the Docker container to access it. (That only works when the container is running.)
* As noted above, it can also be "bind mounted" and then shared between the Docker container and your PC. 
  * There seem to be some performance issues when this is done.
* The <https://github.com/openwebwork/webwork2/wiki/Docker-newbie-instructions> explains how to do this in the section on running `OPL-update`: <https://github.com/openwebwork/webwork2/wiki/Docker-newbie-instructions#running-opl-update>
  * Essentially you need to do as follows, where `webwork_app_1` is assumed to be the proper container name
```
docker container ls      # find the name
docker container exec -it webwork_app_1 bash
```
  * and then you should probably see the correct subdirectory of `/opt/webwork` which should be `/opt/webwork/libraries/`