# connecting to webwork inside a docker container

### Warning: these notes are preliminary and a reminder of the changes needed so that you can access your desktop webwork site with an external ip address.  There is increased risk if your site can be reached from some ip address other than `localhost`. The document `https://github.com/openwebwork/webwork2/wiki/Running-a-production-WeBWorK-server-using-Docker` in this [wiki](https://github.com/openwebwork/webwork2/wiki/Running-a-production-WeBWorK-server-using-Docker) gives suggestions for setting up the webwork site inside Docker so that it is better protected, including obvious things like choosing non-default passwords for databases.

* If your webwork site run nicely with the command `localhost:8080/webwork2` (the choice of the port is up to you)  then you need to make the following changes in the container to access it via
`mydomainName.net:8080/webwork2`. 

1. If your docker container is `webwork2` then in the file `webwork2/docker-compose.yml` uncomment and change the `hosthame:` section to `myDomain.net`. (Do not add a port number or "webwork2" here.)

2.  You can change the port number in the `.env` file by modifiying the environment variable `WEBWORK2_HTTP_PORT_ON_HOST` or by modifying the `ports` section of `docker-compose.yml` near line 187
1. 
