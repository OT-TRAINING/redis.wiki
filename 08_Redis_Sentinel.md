# Redis Sentinel
Redis Sentinel is a distributed system designed to monitor and manage the availability and health of Redis instances in a Redis deployment. It provides high availability for Redis by enabling automatic failover and promoting a slave to a master when the master node becomes unavailable.

# Key Features of Redis Sentinel

## Monitoring
Sentinel constantly monitors the state of Redis instances, checking for issues like network partitions, hardware failures, or software problems.

## **Automatic Failover**
When a master node becomes unreachable or experiences a failure, Redis Sentinel can automatically initiate a failover process, promoting a suitable slave to the master role to ensure continuous operation.

## Quorum-Based Decisions
* Sentinel uses a quorum-based approach to make decisions. It requires a majority of Sentinel nodes to agree on the state of a Redis deployment before taking actions like promoting a slave.

## How Redis Sentinel Works

**Sentinel Nodes**

Deployed as a separate set of nodes, Redis Sentinel instances form a quorum to collectively make decisions about the state of the Redis deployment.

**Periodic Health Checks**

Sentinel nodes periodically check the health of each Redis master and slave by sending "ping" commands. If a node fails to respond within a specified time, Sentinels marks it as potentially down.

**Consensus-Based Decision-Making**

Sentinel nodes communicate with each other to reach a consensus about the state of the Redis deployment. This includes deciding which node should be the master and which should be slaves.

**Automatic Failover**

If a master node is deemed unreachable by the Sentinels, they can initiate an automatic failover. The Sentinels agree on a suitable slave to promote to the master role, ensuring uninterrupted service.

# **Configure Redis Sentinel**
This section demonstrates how to configure the sentinel.conf file to monitor the master server. On both servers, add this configuration file at the following path: /etc/redis/sentinel.conf.
```
sudo nano /etc/redis/sentinel.conf
sentinel monitor mymaster <MASTER_NODE_IP> 6379 quorum
sentinel down-after-milliseconds mymaster 30000           
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```
# **Check the Redis Setup**
```
info replication
```
## Run the below command on both servers to monitor the master Redis server.
```
redis-server /etc/redis/sentinel.conf --sentinel
```