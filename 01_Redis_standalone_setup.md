In this module, we will understand the setup and flow of Redis standalone.

- Create a shell script to install Redis on the system.
- The redis port should work on the 6380 port and be bound to private IP only.
- Create some keys inside the Redis and get the information about it.
- Also, try describing the state and info of redis using `redis-cli.`

**Solution-** 
**Stage 1.-** create a shell script to install redis on the system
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
```

**Note:**
This script is suitable for Debian and Ubuntu-based & RHEL8 systems 

**Now** Execute this script to successfully install redis 
```bash
$ chmod +x install_redis.sh  # To make script executable
$ ./install_redis.sh         # Execute the Script
# then Choose system option o which you are running the script. eg- 1 for redhat, 2 for Ubuntu
```
**Stage 2-** 
- Open the Redis configuration file for port and ip configuration.
```bash
$ sudo nano /etc/redis/redis.conf
```
- In the Redis configuration file, locate the line that specifies the port. By default, it's set to 6379. Change it to 6380:
```bash
port 6380
```
To bind Redis to a private IP address, find the bind directive and set it to the IP address you want to use.
```bash
bind 127.0.0.1 -::1 #Put your Private Ip here
```
- Additionally you can add password
```bash
requirepass YourPassword # Replace YourPassword with actual; password
```
- Save the changes and exit the text editor.
- Restart the Redis service to apply the new configuration:
```bash
sudo systemctl restart redis-server
```
- Verify using 
```bash
redis-cli -h YOUR_PRIVATE_IP -p 6380 -a YourPassword
```
**Stage 3.-**
- Create some keys inside the Redis and get the information about it.
- Open a terminal and run redis-cli to enter into redis:
```bash
redis-cli -h YOUR_PRIVATE_IP -p 6380 -a YourPassword #Replace YOUR_PRIVATE_IP with the IP address you specified in the bind directive & YourPassword with Password
```
- Now run below command
```bash
$ SET mykey "Hello, Redis" #Use SET command to create keys
$ OK                       # Output if success
```
Now Retrieve Information About Keys:
```bash
$ EXISTS mykey             # To check if a key exists, use the EXISTS command
$ (integer) 1              # Output
$ TYPE mykey               # To get the type of a key (e.g., string, list, set), use the TYPE command
$ string                   # Output
$ GET mykey                # To get the value of a key, use the GET command
$ "Hello, Redis"           # Output
$ KEYS *                   # To get information about all keys matching a pattern, use the
$ 1) "mykey"
$ 2) "mykey2"              
```
**Stage 4-**
Describing the state and info of Redis using `redis-cli.`

```bash
$ INFO memory        # to get details about memory usage, you can use
$ INFO replication   # To check replication information, you can use
$ INFO stats         # To obtain statistics about the Redis server, use
```