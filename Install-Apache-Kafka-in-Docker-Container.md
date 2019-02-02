Apache Kafka is an open source platform for building real time data pipelines and streaming apps. It is horizontally scalable, fault-tolerant and superfast. It aims to provide a unified, high-throughput, low-latency platform for handling real-time data feeds.

Kafka is highly used in mircoservices and have great value in setting up on docker. In this blog, I will show you the steps to install Kafka on docker.

### System Requirement:

* Server: PC or sever with minimum 8 GB
* OS – any OS which supports docker installation. In this blog, I am going to show it on Windows 7
* Zookeeper & Kafka images from docker hub

### Procedure:
1. First Step is to create the bridge network to enable communication between Kafka & Zookeeper

   `$ docker network create kafka-net`

   `Note : One can create a subnet with range of IPs`

2. Then download and run zookeeper from docker hub

   `$ docker run -d --name zookeeper --network kafka-net zookeeper:latest`

3. After setting up the container for zookeeper, next pull the image of Apache Kafka from docker hub. For this purpose, we will use ches/kafka repository using command

   `$ docker run -d --name kafka --network kafka-net --env ZOOKEEPER_IP=zookeeper ches/kafka`

   `Note : Add --env KAFKA_ADVERTISED_HOST_NAME=localhost to be able to access from Host`

4. Once kafka container is set up, check if both containers are running using command docker ps

5. Now lets create a topic to validate if kafka is running fine

   `$ docker run --rm --network kafka-net ches/kafka \kafka-topics.sh --create --topic USER_CREATED_TOPIC --replication-factor 1 --partitions 1 --zookeeper zookeeper:2181`

   view list of topics:

   `docker run --rm --network kafka-net ches/kafka \kafka-topics.sh --list --zookeeper zookeeper:2181`

6. In separate terminal, use the below command to start the producer console. Issue below command to produce message to the “USER_CREATED_TOPIC” topic (created in above step):

  `$ docker run --rm --interactive --network kafka-net ches/kafka \kafka-console-producer.sh --topic USER_CREATED_TOPIC --broker-list kafka:9092`

The terminal will wait for our input so enter some message and proceed

7. In another terminal, start the consumer console and see the message is displayed

   `$ docker run --rm --network kafka-net ches/kafka \kafka-console-consumer.sh --topic USER_CREATED_TOPIC --from-beginning --bootstrap-server kafka:9092`

The output on the terminal should be similar to the messages in the producer window

So we have seen how to install Apache Kafka in Docker container and make it work. 