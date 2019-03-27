To easily start up a MySQL container, we create a YAML (.yml) file to have its configurations:
 
```
# Name of the service (can be anything)
mysql: 
    # Name of the container that will be instantiated
    container_name: mysql_container
    restart: always
    # Image that will be used to instantiate mysql containers
    image: mysql/mysql-server:5.7
    environment:
        # The password for the root user
        MYSQL_ROOT_PASSWORD: 'sql_password'
    volumes:
        # The mysql database data is stored in the path /var/lib/mysql of the container. 
        # To be able to start and stop the container without losing the data stored in it, we map the file path 
        # /var/lib/mysql to a directory of the host machine (./data in this case). 
        - ./data:/var/lib/mysql
    ports:
        # Mapping of the host 3306 to the containers 3306 port 
        # The 3306 port of the container is used by the MySQL database
        - 3306:3306
```

This way the only required commands are the following (execute them in the same directory as the YAML file):
- to start the docker container:
```
docker-compose up -d 
```
the -d option makes the container run in the background.
- to stop the docker container:
```
docker-compose down
``` 

