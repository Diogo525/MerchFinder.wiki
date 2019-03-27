To easily start up a MySQL container, we create a YAML (.yml) file to have its configurations:
 
```yml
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

## Database configuration

- To enter the MySQL container and perform actions in the database, the following command is used:
```
docker exec -it mysql_container mysql -uroot -p
```
After entering the root password, we can start enter SQL queries.
```sql
SHOW databases;

CREATE DATABASE merchfinderdb;

USE merchfinderdb;

SHOW tables;

-- Creating a user and giving that user all priviligies to access the database from any IP 
-- address is requiredfor accessing the container database from the host machine.
CREATE USER 'im_user'@'localhost' IDENTIFIED BY 'pass';
GRANT ALL PRIVILEGES ON *.* TO 'im_user'@'%' IDENTIFIED BY 'pass' WITH GRANT OPTION;

CREATE TABLE Products_searches (
    id INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    search_text VARCHAR(200) NOT NULL,
    pname VARCHAR(80) NOT NULL,
    plink VARCHAR(200) NOT NULL,
    pimage_link VARCHAR(200) NOT NULL,
    price DECIMAL(10, 3) NOT NULL,
    currency VARCHAR(5) NOT NULL
);

SHOW tables;

SELECT pname FROM Products_searches;

SELECT pname,search_text,plink,pimage_link,price,currency FROM Products_searches;

SELECT pname,search_text,plink,pimage_link,price,currency 
	FROM Products_searches
	WHERE id=1;
	
SELECT ps.pname,ps.plink,ps.pimage_link,ps.price,ps.currency FROM Products_searches AS ps WHERE search_text='yuy';
```




