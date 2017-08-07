`CLEAR_CACHE` - Clears the cube cache on the cluster or node. Usage:
`
```
CLEAR_CACHE [local]
```

`FLUSH` - Flushes a cube to disk. Usage: 
```
FLUSH cube_name
```

`RECOVER` - Exports metadeta from a 'hostport' and creates them locally. Usage:
```
RECOVER host:port [cube_name]
```

`DROP` - Drop all cubes that match the specified regex. Usage:
```
DROP regex
```

`DROP_LOCAL` - Drops a cube locally. Usage: 
```
DROP_LOCAL cube_name
```

`PURGE` - Purges dropped cubes.


`COMPACT` - Compacts all bricks in a given cube wasting more than threshold cells. Usage:
```
COMPACT cube_name [threshold=0] [local]
```

`COMPACT_ALL` - Compacts all local bricks wasting more than threshold cells.


`UNCOMPRESS` - Uncompresses a cube. Usage: 
```
UNCOMPRESS cube_name [local]
```

`ROLLUP` Rolls up one cube. Usage:
```
ROLLUP cube_name
```

`CLEAN_SMC` - Cleans SMC for the entire cluster.


`RESTORE_BACKUP` - Restores a given cube from a backup. Note the cube must first be dropped. Usage:
```
RESTORE_BACKUP cube_name [relative_path] [cluster_path] [backup_ID] [backup_name] [nodes]
```
Where backup_ID is -1 or an ID for a rocksDB backup. -1 also defaults to the last rocksDB backup. backup_name is an empty or backup file name for a rocksDB/stargate backup (e.g. 2017-05-04_21-09-41.backup), an empty string defaults to the last backup. nodes is a comma-separated list of the nodes over which the cube will get distributed.


`HIBERNATE` - Flushes a cube to disk and removes it from memory. Usage: 
```
HIBERNATE cube_name
```

`HIBERNATE_LOCAL` - Flushes an array to disk and removes it from local memory. Usage:
```
HIBERNATE_LOCAL cube_name
```

`OPTION` - Enables/disables options on a given cube. Usage:
```
OPTION [compress | rollup] cube_name true/false
```
Where true is always the default.


`OPTION_ALL` - Enables/disables options on all local cubes. Usage:
```
OPTION_ALL [compress | rollup] true/false
```
Where true is always the default.


`PURGE_BACKUPS` - Purges old backups. Usage:
```
PURGE_BACKUPS cube_name number_of_backups_to_keep
```

`TIME_ROLLUP` - Time rolls-up a given cube. Usage: 
```
TIME_ROLLUP cube_name
```

`WARMUP` - Loads a cube from disk back to memory. Usage:
```
WARMUP cube_name
```

`COMMIT` - Commits a transaction.


`BACKUP` - Creates a new backup. Usage:
```
BACKUP [cube_name]
```

`DELETE_BACKUP` - Deletes a backup. Usage:
```
DELETE_BACKUP cube_name backup_ID [backup_name]
```
Where backup_ID is -1 or a rocksDB backup ID, and backup_name is a backup file name for a rocksDB/stargate backup.


`SET_MEM_LIMIT` - Set a per-query memory threshold. Usage:
```
SET_MEM_LIMIT memory_limit
```

`REPEAT` - Repeats a command N times. Usage:
```
REPEAT N SELECT * FROM cube_name
```

`BEGIN` - Starts a transaction.


`ROLLBACK` - Rolls back a transaction. Usage: 
```
ROLLBACK transaction_number
```

`SHARDS` - Queries or changes SMC shard assignment. Usage:
```
SHARDS LIST [hostname]
SHARDS ADD shard [hostlist]
SHARDS RM shard [hostlist]
```