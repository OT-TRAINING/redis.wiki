In this module, we will understand the setup and flow of Redis standalone.

- Create a shell script to install Redis on the system.

#!/bin/bash

# Script Description: Install Redis on Debian/Ubuntu System

# Objective:
# This shell script automates the installation of Redis on a Debian/Ubuntu system, providing a convenient way to set up Redis for various purposes.

# Usage Instructions:
# 1. Create a new shell script file (e.g., install_redis.sh) and paste the script into it.

# Script Components:

# 1. Import the Redis GPG Key:
curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg

# 2. Add the Redis Repository:
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list

# 3. Update the Package List:
sudo apt-get update

# 4. Install Redis:
sudo apt-get install redis -y

# 5. Start Redis and Enable Auto-Start:
sudo systemctl start redis-server
sudo systemctl enable redis-server

# Script Description:
# This script simplifies the installation of Redis on a Debian/Ubuntu system. It begins by fetching the Redis GPG key to ensure the integrity of the Redis repository. The script then adds the repository to the system's package sources and updates the package list. After updating, Redis is installed without user confirmation. The Redis server is started and set to automatically launch on system boot.

# Note:
# This script is suitable for Debian and Ubuntu-based systems and provides a convenient means of setting up Redis for development or production purposes.

- The redis port should work on the 6380 port and be bound to private IP only.
- Create some keys inside the Redis and get the information about it.
- Also, try describing the state and info of Redis using `redis-cli.`
