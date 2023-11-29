# Redis Master Configuration

To configure Redis master you need to edit the Redis configuration file which is usually located at "/etc/redis/redis.conf" on Linux systems. You can edit this file to modify various settings, such as port and binding address, and more.
```
sudo nano /etc/redis/redis.conf
```
Locate the line “protected-mode” and Change the values of the protected-mode
```
protected-mode no
```
Locate the line “bind 127.0.0.1::1” and change the entering IP address by the values of the connections you want the Redis server to listen for
```              
bind <Master_IP>
```

Once you are done making changes, save and close the file. Then restart the Redis service to apply the changes:
```
sudo systemctl restart redis-server
```