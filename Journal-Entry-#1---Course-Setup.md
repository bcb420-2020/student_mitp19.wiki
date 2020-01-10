# Journal Entry 1 - Course Setup 

### Table of contents
1. [Objective](#objective)
2. [Date and Time](#date-and-time)
3. [Progress](#progress)
4. [Notes and References](#notes-and-references)

### Date and Time ###
* Started: Tuesday, Jan 07, 2020
* Complete: Tuesday, Jan 07, 2020
* Time Spent: 1 hour 

### Objectives ###
1. Setup student wiki page
2. Add wiki and repo links to the course's Student Wiki Page. 
2. Start course journal
3. Download and install docker
4. Create a new image and container from bcb420 Dockerfile

### Progress ###
* Student wiki setup with ToC, my information and journal link. 
* Docker installed previously

Creating the Docker image was a struggle... follow these steps next time: 
1. Make sure Dockerfile does not have the .txt extension!
2. Create directory (i.e. docker-example) that you want the image to be built in
3. Use command: `docker build -t docker-example`

Creating a Docker container was also a challenge - commands used [1]: \
`docker container create --name container_test -p 80:80 bioconductor/release_core2:R3.6.0_Bioc3.9`
\
General command anatomy: `docker container create --name <container name> -p <port> <image name>`

### Todo ###
1. Figure out how to actually start the container. 
2. See if there is a way to see the container in a web browser as shown in class. 

### Notes and References ###
[1] [Docker docs on creating a container](https://docs.docker.com/engine/reference/commandline/container_create/)