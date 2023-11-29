In this module, we will perform a manual failover in Redis by stopping the original master node and promoting a slave node to become the new master.

Stop the Redis Master Node
```
redis-cli -h master_ip -p master_port SHUTDOWN
```
## Verify New Master Status
Check the status of the new master node to ensure it has taken over:
```
redis-cli -h <new_master_ip> -p <new_master_port>
INFO replication
```
## Reconfigure the Original Master as a Slave
Assuming you've promoted a slave to the master role, and you want to reconfigure the original master as a slave, To achieve this follow the below steps

1. On the original master node, edit its Redis configuration file (usually located at /path/to/redis.conf), remove or comment out the 'slaveof' then Restart the Redis server using the command:
```
sudo systemctl restart redis-server.service
```

2. On the promoted slave node, edit its Redis configuration file and set the ' slaveof ' directive to the IP address and port of the reconfigured salve:
Example 
```
replicaof <masterip> <masterport>
```

## Verify Replication Status
Check the replication status to ensure that the original master is successfully replicating from the new master  
```
redis-cli -h <original_master_ip> -p <original_master_port>
INFO replication
```

"However, manually promoting or configuring a slave as a master is not considered best practice. Ideally, we seek a method where a slave can automatically assume the role of a master when the original master goes down. Redis Sentinel is designed for precisely this purpose, facilitating automatic failover in Redis environments"