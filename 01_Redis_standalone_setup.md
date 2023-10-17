In this module, we will understand the setup and flow of Redis standalone.

- Create a shell script to install Redis on the system.
- The redis port should work on the 6380 port and be bound to private IP only.
- Create some keys inside the Redis and get the information about it.
- Also, try describing the state and info of redis using `redis-cli.`

Solution- 
Step 1.- create a shell script to install redis on the system
```shell
#!/bin/bash

# Install Redis
sudo apt update
sudo apt install redis-server

# Configure Redis port and binding
# Replace 'private_ip' with your private IP address
echo "port 6380" | sudo tee -a /etc/redis/6380.conf
echo "bind private_ip" | sudo tee -a /etc/redis/6380.conf

# Restart Redis
sudo systemctl restart redis-server

# Display a message indicating that Redis has been successfully installed and configured
echo "Redis has been installed and configured."
