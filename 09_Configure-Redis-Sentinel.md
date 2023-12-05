# **Configure Redis Sentinel**
This section demonstrates how to configure the sentinel.conf file to monitor the master server. On all the servers, add this configuration file at the following path: /etc/redis/sentinel.conf.
```
sudo nano /etc/redis/sentinel.conf
sentinel monitor mymaster <MASTER_NODE_IP> 6379 <quorum>
sentinel down-after-milliseconds mymaster 30000           
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```
## **Check the Redis Setup**
Retrieve information about the replication configuration and status of a Redis server. When you run the below command:
```
info replication
```

## monitor master Redis server
Run the below command on both servers to monitor the master Redis server.
```
redis-server /etc/redis/sentinel.conf --sentinel
```


This section shows how to test the failover by stopping the Redis master node manually.

Connect to your master server.

Stop the Redis services on the master server.

## Testing the failover
This section shows how to test the failover by stopping the Redis master node manually.
First Connect to your master server, Then Stop the Redis services on the master server
```
sudo service redis-server stop
```
The Sentinel starts a failover process and promotes a replica to be the new master.