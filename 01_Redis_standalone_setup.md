In this module, we will understand the setup and flow of Redis standalone.

- Create a shell script to install Redis on the system.
- The redis port should work on the 6380 port and be bound to private IP only.
- Create some keys inside the Redis and get the information about it.
- Also, try describing the state and info of redis using `redis-cli.`

**Solution-** 
**Step 1.-** create a shell script to install redis on the system
```shell
#!/bin/bash
# Ask the user for their choice

echo "Which platform would you like to install Redis on?"

echo "1. Red Hat"

echo "2. Ubuntu"

read -p "Enter your choice (1/2): " choice

# Check the user's choice and install Redis accordingly

if [ $choice -eq 1 ]; then

# Install Redis on Red Hat using yum
  sudo yum install -y redis

# Start Redis and Enable Auto-Start:
  sudo systemctl start redis
  sudo systemctl enable redis

# Show Redis running status on Red Hat
  sudo systemctl status redis
  echo "Redis has been installed on Red Hat using yum."

elif [ $choice -eq 2 ]; then

# Import the Redis GPG Key:
  sudo apt install lsb-release curl gpg -y
  curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

# Add the Redis Repository:
  echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

#Install redis
  sudo apt-get install redis

# Start Redis and Enable Auto-Start:
  sudo systemctl start redis-server
  sudo systemctl enable redis-server

# Show Redis running status on Ubuntu
  sudo systemctl status redis-server
  echo "Redis has been installed on Ubuntu."
else
  echo "Invalid choice. Please select 1 for Red Hat or 2 for Ubuntu."
fi
exit

# Display a message indicating that Redis has been successfully installed and configured
echo "Redis has been installed and configured."
```

**Note:**
This script is suitable for Debian and Ubuntu-based & RHEL8 systems 

**Now** Execute this script to successfully install redis 
- chmod +x install_redis.sh  # To make script executable
- ./install_redis.sh         # Execute the Script
- then Choose system option o which you are running the script. eg- 1 for redhat, 2 for Ubuntu


 
