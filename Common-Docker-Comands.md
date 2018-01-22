### Processes 
View all docker processes currently running

```docker ps```

Build Image 
Builds a docker image from a dockerfile

```docker build -t <tagname> <location> 
docker build -t class-02 .
```

docker commit
Saves the latest state of the container as an image. Use `docker ps` to get container tag 

Use the value from the container ID along with your Docker cloud username to
create a new tag named `class-02-exercise-01` within YOUR repo

Run `docker commit <CONTAINER ID> <REPO NAME>:<TAG NAME>`

So if my Docker cloud username was sallyjones and my repository was data-viz my
command would look like:

`docker commit 8478971ee193 sallyjones/data-viz:class-02-exercise-01`

## Pushing a new image

You can push a new image to Docker cloud using the repository name. Assuming
the values from the example above I could run:

`docker push sallyjones/data-viz:class-02-exercise-01`

And view my results at https://cloud.docker.com/swarm/leetrout/repository/docker/leetrout/unc-data-viz/general