In this module, we will understand the setup and flow of Redis standalone.

- Create a shell script to install Redis on the system.
- The redis port should work on the 6380 port and be bound to private IP only.
- Create some keys inside the Redis and get the information about it.
- Also, try describing the state and info of redis using `redis-cli.`

## Task 2: Redis Data Structures and Operations

**Objective:** This tasks focuses on Redis data structures and how to perform operations on them.

**Tasks:**

1. Create a Python or any other suitable script that connects to the Redis server.
2. Using Redis data structures, store a list of your favorite books and a set of your favorite movies.
3. Implement operations to add, remove, and retrieve items from these data structures.
4. Retrieve the intersection of the set of books and movies to find any common elements.


# Assignment 4: Redis Data Persistence and Backup Strategies

**Task: 04_Redis_Data_Persistence**

**Objective:** This assignment explores data persistence in Redis and strategies for ensuring data durability and reliability.

## Tasks:

**Snapshot Persistence (RDB):**

1. Configure Redis to use RDB (Redis DataBase) snapshot-based persistence.
2. Set a key-value pair in Redis, for example, "user:1" with some sample data (e.g., user details).
3. Use the `SAVE` command to manually trigger a snapshot save.
4. Modify the data associated with "user:1."
5. Use the snapshot file to revert to the previous state and verify that the data has been rolled back.

**Append-Only File (AOF) Persistence:**

1. Configure Redis to use AOF (Append-Only File) persistence.
2. Set a key-value pair in Redis, for example, "product:101" with sample data (e.g., product details).
3. Write a series of Redis commands that modify this key, such as updating the price or description.
4. Manually inspect the AOF file to see how it records these commands.
5. Simulate a server crash and then restart it. Confirm that the data remains consistent by examining the restored data from the AOF file.

**Backup Strategies:**

1. Discuss different backup strategies for Redis data, including scheduled snapshots (RDB) and periodic AOF file backups.
2. Develop an automatic backup plan for your Redis instance. Schedule automatic snapshots and AOF file backups at regular intervals.

## At last :

1. Write a report summarizing Redis data persistence and backup strategies.
2. Explain the importance of Redis data persistence mechanisms in ensuring data durability and the role of backup strategies in preventing data loss.
