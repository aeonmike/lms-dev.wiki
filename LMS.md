Moodle - Docker installation

`Pre-requisites`

```
• Ubuntu 20.04
• Moodle 3.9.2
• MariaDB 10.5.5
```


apt-get update
apt-get install docker.io

## Create a Docker network.

```
docker network create moodle-network
```

## Download the MariaDB docker image from the online repository.

```
docker pull mariadb
```

## Download the Moodle docker image from the online repository.

```
docker pull bitnami/moodle
```

## List the Docker images installed on your system.

```
docker images
```

Here is the command output:

```
REPOSITORY              TAG                 IMAGE ID            CREATED             SIZE
bitnami/moodle          latest              3a8761542378        4 hours ago         1.16GB
mariadb                 latest              cbbff8572fa8        3 days ago          406MB
```

## Create a docker volume to store the MariaDB persistent data.


```
docker volume create mariadb-data
```

## Verify the persistent data directory.

```
docker volume inspect mariadb-data
```

Here is the command output:

```
[
    {
        "CreatedAt": "2020-09-19T16:13:00Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/mariadb-data/_data",
        "Name": "mariadb-data",
        "Options": {},
        "Scope": "local"
    }
]
```

## Optionally, create a symbolic link to an easier access location.


```
ln -s /var/lib/docker/volumes/mariadb-data/_data /mariadb
```

## Start a MariaDB container with persistent data storage.

```
docker run -d --name moodledb -v mariadb-data:/var/lib/mysql --network moodle-network -e "MYSQL_ROOT_PASSWORD=YouRootPassword" -e MYSQL_USER=YourMoodleUser -e "MYSQL_PASSWORD=YourMySQLPassword" -e "MYSQL_DATABASE=moodle" mariadb
```

## Example

```
docker run -d --restart unless-stopped --name moodledb -v mariadb-data:/var/lib/mysql --network moodle-network -e "MYSQL_ROOT_PASSWORD=Password1234" -e MYSQL_USER=moodle -e "MYSQL_PASSWORD=Password1234" -e "MYSQL_DATABASE=moodle" mariadb
```


Here is the command output:
`
2df3ce59a3d8e52723554258d2781da37223249848064b0cadb1c80e57d0d1d0
`

## In our example, the MariaDB image was used to start a new container.

The new container has persistent data storage.

* The container ID is 2df3ce59a3d8e52723554258d2781da37223249848064b0cadb1c80e57d0d1d0.

* The database ROOT account password configured was YourRootPassword

* A database named Moodle was created.

* A database account named Moodle was created and the password YourMySQLPassword was configured.

## Create a docker volume to store Moodle persistent data.

```
docker volume create moodle-data
```

## Verify the persistent data directory.

```
docker volume inspect moodle-data
```

Here is the command output:


```
[
    {
        "CreatedAt": "2020-09-20T19:02:51Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/moodle-data/_data",
        "Name": "moodle-data",
        "Options": {},
        "Scope": "local"
    }
]
```

## Optionally, create a symbolic link to an easier access location.


```
ln -s /var/lib/docker/volumes/moodle-data/_data /moodle
```

## Start a Moodle container with persistent data storage.

```
docker run -d --name moodle -p 80:8080 -p 443:8443 -v moodle-data:/bitnami/moodle --network moodle-network -e "MOODLE_DATABASE_HOST=moodledb" -e "MOODLE_DATABASE_USER=moodle" -e "MOODLE_DATABASE_PASSWORD=yourpass" -e MOODLE_DATABASE_NAME=moodle bitnami/moodle:latest
```
## Example

```
docker run -d --name moodle -p 80:8080 -p 443:8443 -v moodle-data:/bitnami/moodle --network moodle-network -e "MOODLE_DATABASE_HOST=moodledb" -e MOODLE_DATABASE_USER=moodle -e "MOODLE_DATABASE_PASSWORD=Password1234" -e "MOODLE_DATABASE_NAME=moodle" bitnami/moodle:latest
```

Here is the command output:

`5db92cf1bf78b7117350a2943fd5002d35073bdbbf3a0175a2ee0223a7156431`

* In our example, the Moodle image was used to start a new container.

* The new container has persistent data storage.

* The container ID is 5db92cf1bf78b7117350a2943fd5002d35073bdbbf3a0175a2ee0223a7156431.

* It may take up to 5 minutes for Moodle to finish the installation process.



## Open your browser and enter the IP address of your web server.

In our example, the following URL was entered in the Browser:

• http://DockerIP

The Moodle web interface should be presented, click on the Login option.

On the prompt screen, enter the following information.

• Username: user
• Password: bitnami

## Verify the status of all Docker containers using the following command:

```
docker ps -a
```

Verify the status of a container.

```
docker ps -a -f name=moodle
docker ps -a -f name=moodledb
```

## To stop a container, use the following command:

```
docker container stop moodle
docker container stop moodledb
```

To start a container, use the following command:

```
docker container start moodle
docker container start moodledb
```

To restart a container, use the following command:

```
docker container restart moodle
docker container restart moodledb
```

## In case of error, use the following command to verify the container logs.

```
docker logs moodle
docker logs moodledb
```

In our examples, we demonstrated how to manage Moodle containers.