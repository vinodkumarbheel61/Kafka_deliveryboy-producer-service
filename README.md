
// Start Zookeeper

bin\windows\zookeeper-server-start.bat .\config\zookeeper.properties

// Start Kafka Server

bin\windows\kafka-server-start.bat .\config\server.properties

// Generate a Cluster UUID

bin\windows\kafka-storage.bat random-uuid

// Format Log Directories
bin\kafka-storage.bat format --standalone -t [uuid] -c config\server.properties

// Create Topic

bin\windows\kafka-topics.bat --create --topic user-topic --bootstrap-server localhost:9092

// Describe Topic

bin\windows\kafka-topics.bat --describe --topic user-topic --bootstrap-server localhost:9092

// Start the Producer

bin\windows\kafka-console-producer.bat --topic user-topic --bootstrap-server localhost:9092

// Start the Consumer

bin\windows\kafka-console-consumer.bat --topic user-topic --from-beginning --bootstrap-server localhost:9092

// Producer Properties

# Producer
server.port=8081
spring.kafka.producer.bootstrap-servers=localhost:9092
spring.kafka.producer.key-serializer=org.apache.kafka.common.serialization.StringSerializer
spring.kafka.producer.value-serializer=org.apache.kafka.common.serialization.StringSerializer