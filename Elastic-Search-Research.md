## Elastic Search Replica:
Precondition:
My environment, a .exe installer, a zip installer. .exe install will add environment variables in the local system, if you want to set up the shard & replica in the same machine, kindly remember to modify the bat script in the es_home\conf folder.
1) In the same cluster, all nodes use the same cluster name
cluster.name: elasticsearch
2) configure if the node stores data
node.data: true
3) define log, data path:
path.data: H:\elastic\6.0.0\data
path.log: H:\elastic\6.0.0\logs
4) define transport ip & port
transport.tcp.port: 9301
transport.host: 192.168.0.131
5) define bind address of current node
network.bind_host: 192.168.0.131
6) defind publish host:
network.publish_host:192.168.0.131
7) define enabled http:
http.enabled: true
8) define node attribute(can be master or not)
node.master: true
9) define unicast attributes to configure the replica:
discovery.zen.minimum_master_nodes: 2
discovery.zen.fd.ping_timeout: 120s
discovery.zen.fd.ping_retries: 6
discovery.zen.fd.ping_interval: 20s
discovery.zen.ping.unicast.hosts: ["192.168.0.131:9301","192.168.0.131:9300"]
node.max_local_storage_nodes: 256

The full example for replica:

>bootstrap.memory_lock: false   
>cluster.name: elasticsearch   
>http.port: 9200   
>node.data: true   
>node.ingest: true   
>node.master: true   
>node.name: rmbin   
>path.data: H:\elastic\6.0.0\data   
>path.logs: H:\elastic\6.0.0\logs   
>transport.tcp.port: 9300   
>transport.host: 192.168.0.131   
>network.bind_host: 192.168.0.131   
>network.publish_host: 192.168.0.131   
>http.enabled: true   
>discovery.zen.minimum_master_nodes: 2   
>discovery.zen.fd.ping_timeout: 120s   
>discovery.zen.fd.ping_retries: 6   
>discovery.zen.fd.ping_interval: 20s   
>discovery.zen.ping.unicast.hosts: ["192.168.0.131:9301","192.168.0.131:9300"]   
>node.max_local_storage_nodes: 256      

## Kibana configuration
1. Get the zip file from Elastic.co
2. Configure the elastic search server connection
%kibana home%\config\kibana.yml
  1) Define kibana server bind ip: 
    server.host: 192.168.0.131
  2) Configure kibana name:
    server.name: "My Kibana"
  3) Configure kibana index
    kibana.index: ".kibana"
  4) Configure the connection to elastic search:
    elasticsearch.url: "http://192.168.0.131:9201"
  5) Start up and access http://192.168.0.131:5601

## Configure logstash
  1) Download Logstash on elastic host
  2) Create a file named logstash.conf in folder $logstash$\config
  3) Add below contnet
`input {
	tcp {
	port=>5549        
	}
}
output {
	elasticsearch {
	hosts => ["192.168.0.131:9201"]
	index => "test-logstash-%{+YYYY-MM}"         
	}
}`
  6) Logstash start up
    > logstash.bat -f ../config/logstash.conf
  7) check the console, API endpoint 9600 is shown.
    http://192.168.0.131:9600

   Some holes when installing ELK:
1. X-Pack:
    Status changed from uninitialized to red - Authentication Exception:
Make sure below element is added in Kibana and elastic search:
xpack.security.enabled: false (kibana.yml in kibana and elasticsearch.yml in elastic).

2. Input/output multiple files
    input {
	file{
		type => "suppqa3_921_biz"
		path => ["C:/QA_Center/9.1.X_Oracle_MAT/av.biz/log/server.log"]
	}
	file{
		type => "suppqa3_921_web"
		path => ["C:/QA_Center/9.1.X_Oracle_MAT/av.web/log/server.log"]
	}
}	
output {
	if [type] == "suppqa3_921_biz" {
		elasticsearch {
			action => "index"
			hosts => ["192.168.0.113:9200"]
			index => "biz921-suppqa3"
		}
	}
	if [type] == "suppqa3_921_web" {
		elasticsearch {
			action => "index"
			hosts => ["192.168.0.113:9200"]
			index => "web921-suppqa3"
		}
	}
	stdout {
		codec => rubydebug
	}
}

3. Running elastic search as a service:
    c:\elasticsearch-{version}bin>service install

Most of time, stack trace information will be recorded in the log, to fetch the stack trace, need to configure the multiple line input for logstash, below is the example of how to fetch the stack trace:
>file{
    type => "suppqa3_920_aca"
    path => ["C:/inetpub/Log/920_MASS/*.log"]
		codec => multiline {
			pattern => "^%{TIMESTAMP_ISO8601}"
			negate => true
			what => "previous"
		}
	}
Above pattern identities that if the log doesn't begin with timestamp, then this lien shoule follow the previous line.