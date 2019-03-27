The spotify/kafka docker image already includes Zookeeper so we don't need to link it with Kafka externally.

The port mappings are as follow:
  - "2181:2181" for Zookeeper
  - "9092:9092" for Kafka

Configuring Kafka:

1. Use docker run command to instantiate a Kafka container:

```
docker run -d -p 2181:2181 -p 9092:9092 --env ADVERTISED_HOST=kafka --env ADVERTISED_PORT=9092 --hostname kafka --name kafka spotify/kafka
``` 

2. Create a topic in the kafka server
```
docker exec kafka /opt/kafka_2.11-0.10.1.0/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic testTopic
```

3. Test Producer and Consumer interaction with the created topic

    - In the same terminal:
```
docker inspect kafka | grep IPAddress

--------------------------------
Output:

    "SecondaryIPAddresses": null,
    "IPAddress": "172.17.0.2",
         "IPAddress": "172.17.0.2",
```
  3.1 In a new terminal create a kafka producer(specify the IP address obtained above in the command):

```
docker run -it --rm --link kafka spotify/kafka /opt/kafka_2.11-0.10.1.0/bin/kafka-console-producer.sh --broker-list 172.17.0.2:9092 --topic testTopic
```

  3.2 In another new terminal create a kafka consumer:

```
docker run -it --rm --link kafka spotify/kafka /opt/kafka_2.11-0.10.1.0/bin/kafka-console-consumer.sh --bootstrap-server 172.17.0.2:9092 --topic testTopic --from-beginning
```
  3.3 In the kafka producer terminal enter a word. In the kafka consumer terminal that word should appear.

4. List all topics

```
docker ps
docker exec -it kafka bash

root@kafka:/opt/kafka_2.11-0.10.1.0/bin# ./kafka-topics.sh --list --zookeeper localhost:2181
```

5. Delete topic

```
docker ps
docker exec -it kafka bash

root@kafka:/opt/kafka_2.11-0.10.1.0/bin# ./kafka-topics.sh --delete --zookeeper localhost:2181 --topic testTopic
```




