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
Update the configuration of the original master to replicate from the new master
```
redis-cli -h <original_master_ip> -p <original_master_port>
SLAVEOF <new_master_ip> <new_master_port>
```

## Verify Replication Status
Check the replication status to ensure that the original master is successfully replicating from the new master  
```
redis-cli -h <original_master_ip> -p <original_master_port>
INFO replication
```