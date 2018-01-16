## Download Community Version 
(not enterprise or pro versions)
[Docker Mack Client](https://store.docker.com/editions/community/docker-ce-desktop-mac)
[All other Docker Installs](https://www.docker.com/community-edition#/download)

Walk through the install steps.

## Create a Docker Cloud Login
I suggest making it the same as your GitHub user if available. 
[Docker Cloud Login](https://cloud.docker.com)
We will use this later on...

Start the App Docker via Applications Folder or I prefer Spotlight.
It will appear in the top tool bar:
<img width="50%" src="https://image.ibb.co/b9ED7R/Screen_Shot_2018_01_15_at_9_16_06_PM.png" alt="Screen_Shot_2018_01_15_at_9_16_06_PM" border="0">

Docker works from the command line. Common commands
* docker ps (processes) | view all containers
* docker images | view all available images
* docker run image-tag | start a new container with a specific image
* docker commit container-id tag-name  | save the current state of a container
* docker build [params]  | build a container from a specific image
* docker kill container-id  | End a specific container 

