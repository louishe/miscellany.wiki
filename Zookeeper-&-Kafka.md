1. Run Kafka on windows. 
1) Download Kafaka.   
2) Install Cygwin.   
3) Modify file Kafka\bin\kafka-run-class.sh and the change is below:
>exec $JAVA $KAFKA_HEAP_OPTS $KAFKA_JVM_PERFORMANCE_OPTS $KAFKA_GC_LOG_OPTS $KAFKA_JMX_OPTS $KAFKA_LOG4J_OPTS -cp $CLASSPATH $KAFKA_OPTS "$@"   
     
to   
      
>exec java $KAFKA_HEAP_OPTS $KAFKA_JVM_PERFORMANCE_OPTS $KAFKA_GC_LOG_OPTS $KAFKA_JMX_OPTS $KAFKA_LOG4J_OPTS -cp `cygpath -wp $CLASSPATH` $KAFKA_OPTS "$@"     
4) Configure kafka configuration   
>Key attributes in server.properties:   
>broker.id=0     
>port=9092     
>log.dirs=E:/bak/kafaka/logs     
>zookeeper.connect=localhost:2181    
>zookeeper.connection.timeout.ms=6000     
5) In the bin folder, open a command then call the sh and start up the kafka service:     
>kafka-server-start.sh config/server.properties  
6) Create a topic which only has one partition   
>kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic mytest-topic   
>(Here created a top named mytest-topic)   
7) Create a producer       
>kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic mytest-topic    
`configure producer.properties`   
`bootstrap.servers=localhost:9092`   
`producer.type=sync`   
>(Here this producer can create message to the topic mytest-topic)    
8) Create a consumer   
>kafka-console-producer.sh --broker-list localhost:9092 --topic mytest-topic    
>`configure consumer.properties`    
`bootstrap.servers=localhost:9092`    
`group.id=mytesttopic`    
`zookeeper.connect=localhost:2181`    
`zookeeper.connection.timeout.ms=60000`   
>(Here this consumer can get message from this topic mytest-topic)   

Tips: We can enter the message on the producer console and see the message is received on the consumer console.

PS:
>在一个分布式数据库系统中，如果各节点的初始状态一致，每个节点都执行相同的操作序列，那么他们最后能得到一个一致的状态。为保证每个节点执行相同的命令序列，需要在每一条指令上执行一个“一致性算法”以保证每个节点看到的指令一致

2. Run ZooKeeper:
   1) Download Zookeeper.    
   2) Configure initial file zoo.cfg.       
>tickTime=2000    
>dataDir=E:/bak/zokeeper/data    
>clientPort=2181    
>  3) Run bin/zkServer.cmd to start up zookeeper service.  

3. Configure zookeeper cluser:
   Notice: Zookeeper cluster cannot be installed on the same machine, this means one machine one zookeeper service.
   1) Follow above steps to configure the basic configuration.   
   2) Add below 2 points to the configuration file zoo.cfg:   
  >initLimit=5     
  >syncLimit=2   
  >  3) Create a file myid in the log folder, add the cluster configuration:    
  >server.1=louis-he:2888:3888      
  >server.2=suppqa3-ora:2887:3887     
  >server.3=ads-server:2889:3889     

`server.A=B:C:D -- A, just a number to diff the server, B is the host which the zookeeper service is on, C and D are the ports, if C port cannot connect, then use D.`   

4. There are 3 kinds of mode: Leader, Follower, and Observer, we can configure the zookeeper service as the observer like below:   
>server.3=ads-server:2889:3889:observer  