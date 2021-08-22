__We recommend to consider taking the course [DevOps with Docker](https://devopswithdocker.com/).__

## Installation

Install Docker [Engine](https://docs.docker.com/engine/install/) and Docker [Compose](https://docs.docker.com/compose/install/) according to the instructions.

## Commands

Here are useful commands gathered that are essential when working with the project.

See that docker and docker-compose might require __sudo__ rights. Luckily this isn't the case in the _ohtup-staging_ but propably on your own machine. One possible solution is in [here](https://docs.docker.com/engine/install/linux-postinstall/).

### Start with a clean sheet

Shutting down with:

```SHELL
docker-compose down
```

After this check the ID of the docker container('s) that holds your database:

```SHELL
docker container ls -a
```

And remove the container with the rm command (in this example the ID is 40d93a37 -- usually giving a few first characters is enough):

```SHELL
docker container rm 40d
```

After this you can start your project again with the command

```SHELL
docker-compose up --build
```

### Useful and needed docker commands in the staging

If there is changes that require more than Watchtower's restarting actions, do the following in the given order:

1. Stopping the project (in the project folder with the _docker-compose.yml_ -file):

```SHELL
docker-compose down
```

2. Listing running containers (perhaps want to see what's the names of the containers):

```SHELL
docker container ls
```

To see all the containers, even the stopped ones, add the flag -a.

3. Removing container (removing your project's old containers might be needed when creating new ones):

```SHELL
docker container rm qleader-db  # Here is an example so replace the container name "qleader-db" with correct one!
```

- See that the container is stopped before trying to remove it. For this there are more options like _stop_ and _kill_ (or docker-compose down, if you are in the project folder) depending on the situation.

4. Building project (in the beginning or if there are some bigger changes, for example, changes in the database)

```SHELL
docker-compose up --build -d
```

5. Restarting (might be needed if some changes has been made)

```SHELL
docker-compose restart
```

- Note that restarting is useful in the project folder _/qleader_ and in the _/nginx_