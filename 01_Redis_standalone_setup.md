In this module, we will understand the setup and flow of Redis standalone.

- Create a shell script to install Redis on the system.
- The redis port should work on the 6380 port and be bound to private IP only.
- Create some keys inside the Redis and get the information about it.
- Also, try describing the state and info of redis using `redis-cli.`

**Solution-** 
**Step 1.-** create a shell script to install redis on the system
```shell
#!/bin/bash

# Import the Redis GPG Key:
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

# Add the Redis Repository:
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

# Update the Package List:
sudo apt-get update

# Configure Redis port and binding
# Replace 'private_ip' with your private IP address
echo "port 6380" | sudo tee -a /etc/redis/6380.conf
echo "bind private_ip" | sudo tee -a /etc/redis/6380.conf

# Start Redis and Enable Auto-Start:
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Display a message indicating that Redis has been successfully installed and configured
echo "Redis has been installed and configured."
```

**Note:**
This script is suitable for Debian and Ubuntu-based systems and provides a convenient means of setting up Redis for development or production purposes."

**Now** Execute this script to successfully install redis 
- chmod +x install_redis.sh  # To make script executable
- ./install_redis.sh         # Execute the Script
 
