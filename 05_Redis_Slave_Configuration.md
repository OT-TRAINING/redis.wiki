To configure Redis slave you need to edit the Redis configuration file it is usually located at "/etc/redis/redis.conf " on Linux systems. You can edit this file to modify various settings, such as port and binding address, and more.
Locate the line “protected-mode” and Change the values of the protected-mode
```
protected-mode no
```
Locate the line “bind 127.0.0.1 ::1” and replicaof 127.0.0.0 6379 and Change the entering IP address by the values of the connections you want the Redis server to listen for
```              
bind <Slave_Ip>
replicaof <masterip> <masterport>
```
After changing the parameter values in the configuration file now we need to restart the Redis server as follows.
```
sudo systemctl restart redis-server.service
```