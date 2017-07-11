Here you will find descriptions of some addition CQL commands that will help you manage your Cubrick cluster and cubes.

# Navigating CQL

<br>

`HELP` - Displays the CQL help menu. 

<br>

`QUIT` - Exits the CQL command line. `EXIT` will also work.

<br>

`CONNECT` - Connect to a different tier. Usage:
```
CONNECT [cluster_name|host:port]
```

<br>


`SHOW` - Shows all CQL runtime options and their current values.

<br>

`SET` - Sets a CQL runtime option to 'true'. Usage:
```
SET option_name
```

<br>

`UNSET` - Sets a CQL runtime option to 'fasle'. Usage:
```
UNSET option_name
```


<br>

# Retrieving Info

<br>

`EXPORT_ALL` - Returns the schema for every cube in your cluster.

<br>

`LIST` - Returns all available cubes in your cluster. Usage:
```
LIST [regex]
```

<br>

`LIST_LOCAL` - Returns all available cubes in your current host. Usage:
```
LIST_LOCAL [regex]
```

<br>

`LABELS` - Returns a list of all the labels for a given dimension in a given cube. Usage:
```
LABELS cube_name dimension_name
```

<br>

`EXPORT` - Returns a detailed schema for a given dimension in a given cube. Usage:
```
EXPORT cube_name
```

<br>

`DESCRIBE` = Returns a smaller, nicely-formatted schema for a given cube. Usage:
```
DESCRIBE cube_name
```

<br>

`MLIST` - Lists all available cubes in your cluster, sorted by memory usage, low-to-high. Usage:
```
MLIST [regex]
```

<br>

`MLIST_LOCAL` - Lists all available cubes in your current host, sorted by memory usage, low-to-high. Usage:
```
MLIST_LOCAL [regex]
```

<br>

`CLUSTER_STATS` - Returns statistics about your cluster's nodes.

<br>

`DISK_STATS` - Returns disk statistics for a given cube. Usage:
```
DISK_STATS cube_name
```

<br>

`CLIST` - Lists all available cubes in your cluster, sorted by row count. Usage:
```
CLIST [regex]
```

<br>

`CLIST_LOCAL` - Lists all available cubes in your current host, sorted by row count. Usage:
```
CLIST_LOCAL [regex]
```

<br>

`LIST_BACKUPS` - Returns all available backups for a given cube. Usage:
```
LIST_BACKUPS cube_name
```

<br>

`BRICK_LIST` - Returns a list of active bricks in a given array. Usage:
```
BRICK_LIST cube_name
```

<br>

`NODE_MAP` - Returns a cluster node map.

<br>

`WHO_AM_I` - Returns information about the node you're connected to.

<br>

`MEMORY` - Returns a footprint of the server's memory usage.

<br>

`LIST_TRANSACTIONS` - Lists all active transactions.

<br>

`ACCESS_TIME` - Returns the date and time when a given cube was last accessed. Usage:
```
ACCESS_TIME cube_name
```

<br>

`DESC_STRING` - Returns a given cube's serialized schema. Usage:
```
DESC_STRING cube_name
```

<br>

`LIST_GROUPS` - Returns the current node's groups arranged by memory use. Usage:
```
LIST_GROUPS group_size [sort_field]
```
Where `sort_field` can be any of the following: `group/max_memory/min_memory/avg_memory/first_node/last_node/host`

<br>

`STATS` - Returns statistics about a given cube. Usage:
```
STATS cube_name [LOCAL]
```

<br>

`ANALYZE` - Returns an analysis of a given SELECT statement. Usage:
```
ANALYZE SELECT * FROM cube_name
```

<br>

`DEBUG` - Lets you execute a SELECT statement in debug mode. Usage:
```
DEBUG SELECT * FROM cube_name
```

<br>

`LABEL_CHECK` - Checks if labels in a given cube are consistent. Usage: 
```
LABEL_CHECK cube_name
```

<br>

# Data Manipulation

<br>

`CLEAR_CACHE` - Clears the cube cache on the cluster or node. Usage:
```
CLEAR_CACHE [local]
```

<br>

`FLUSH` - Flushes a cube to disk. Usage:
```
FLUSH cube_name
```

<br>

`RECOVER` - Exports metadeta from a 'hostport' and creates them locally. Usage: 
```
RECOVER host:port [cube_name]
```

<br>

`DROP` Drop all cubes that match the specified regex. Usage:
```
DROP regex
```

<br>

`DROP_LOCAL' - Drops a cube locally. Usage:
```
DROP_LOCAL cube_name
```

<br>

`PURGE` - Purges dropped cubes.

<br>

`COMPACT` - Compacts all bricks in a given cube wasting more than threshold cells. Usage:
```
COMAPCT cube_name [threshold = 0] [local]
```

<br>

`COMPACT_ALL` - Compacts all local bricks wasting more than threshold cells.

<br>

`UNCOMPRESS` - Uncompresses a cube. Usage:
```
UNCOMPRESS cube_name [local]
```

<br>

`ROLLUP` - Rolls up one cube. Usage:
```
ROLLUP cube_name
```

<br>

`RESTORE_BACKUP` - Restores a given cube from a backup. Note the cube must first be dropped. Usage:
```
RESTORE_BACKUP cube_name [relative_path] [cluster_path] [backup_ID] [backup_name] [nodes]
```
Where `backup_ID` is -1 or an ID for a rocksDB backup. `backup_name` is an empty or backup file name for a rocksDB backup, an empty string defaults to the last backup. `nodes` is a comma-separated list of the nodes over which the cube will get distributed.

<br>

`HIBERNATE` - Flushes a cube to disk and removes it from memory. Usage:
```
HIBERNATE cube_name
```

<br>

`HIBERNATE_LOCAL` - Flushes an array to disk and removes it from local memory. Usage:
```
HIBERNATE_LOCAL cube_name
```

<br>

`OPTION` - Enables/disables options on a given cube. Usage:
```
OPTION [compress | rollup] cube_name true/false
```
Where `true` is always the default.

<br>

`OPTION_ALL` - Enables/disables options on all local cubes. Usage:
```
OPTION_ALL [compress | rollup] true/false
```
Where `true` is always the default.

<br>

`PURGE_BACKUPS` - Purges old backups. Usage:
```
PURGE_BACKUPS cube_name number_of_backups_to_keep
```

<br>

`TIME_ROLLUP` - Time rolls-up a given cube. Usage:
```
TIME_ROLLUP cube_name
```

<br>

`WARMUP` - Loads a cube from disk back to memory. Usage:
```
WARMUP cube_name
```

<br>

`COMMIT` - Commits a transaction.

<br>

`BACKUP` - Creates a new backup. Usage:
```
BACKUP [cube_name]
```

`DELETE_BACKUP` - Deletes a backup. Usage:
```
DELETE_BACKUP cube_name backup_ID [backup_name]
```
Where `backup_ID` is -1 or a rocksDB backup ID, and `backup_name` is a backup file name for a rocksDB backup.

<br>

`SET_MEM_LIMIT` - Set a per-query memory threshold. Usage:
```
SET_MEM_LIMIT memory_limit
```

<br>

`REPEAT` - Repeats a command N times. Usage:
```
REPEAT N SELECT * FROM cube_name
```

<br>

`BEGIN` - Starts a transaction.

<br>

`ROLLBACK` - Rolls back a transaction. Usage:
```
ROLLBACK transaction_number
```

<br>

# Admin Commands

<br>

The commands below are for admin users only.

<br>

`GRANT` - Grants users access to a certain schema. Usage:
```
GRANT [role name] [read/write/readwrite] [cube_name]
```

<br>

`ADDROLE` - Creates a new role. Usage:
```
ADDROLE role_name
```

<br>

`ASSIGN` - Assigns users to a role. Usage:
```
ASSIGN user_name role_name
```