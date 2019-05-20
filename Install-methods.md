Deploy Train Ticket with docker-compose
## Local environment
    (1) jdk1.8
    (2) maven
    (3) docker
    (4) docker-compose

## Step 1: Build docker image
    In this step, you will build the docker images.   
    (1) Move all directory whose name is start with "ts-" to your server.   
    (2) Move pom.xml and docker-compose.xml to your server to the same directory with "ts-..." directories.   
    (3) Open the terminal and enter the directory where pom.xml loacted.   
    (4) Use the instruction: `mvn clean package`. And waiting for build success.   
    (5) Use the instruction: `docker-compose build.` And waiting for build success.

## Step 2: Upload docker image to docker registry
    In this step, you will upload you docker image to your docker registry `if you need`.   
    (1) Use the instructions in Part1 in [Docker Tag&Upload.md] to tag your docker images.   
    (2) Use the instructions in Part2 in [Docker Tag&Upload.md] to upload the docker images.   

## Step 3: Start the service
    (1) Use the instruction: `docker-compose up` And wating for all services startup

## k8s
dsds