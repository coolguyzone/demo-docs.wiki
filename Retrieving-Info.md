`EXPORT_ALL` - Returns the schema for every cube in your cluster.


`LIST` - Returns all available cubes in your cluster. Usage:
```
LIST [regex]
```

`LIST_LOCAL` - Returns all available cubes in your current host.  Usage:
```
LIST_LOCAL [regex]
```

`LABELS` - Returns a list of all the labels for a given dimension in a given cube. Usage:
```
LABELS cube_name dimension_name
```

`EXPORT` - Returns a detailed schema for a given cube. Usage: 
```
EXPORT cube_name
```

`DESCRIBE` - Returns a smaller, nicely-formatted schema for a given cube. Usage:
```
DESCRIBE cube_name
```

`MLIST` - Lists all available cubes your cluster, sorted by memory usage, low-to-high. Usage:
```
MLIST [regex]
```

`MLIST_LOCAL` - Lists all available cubes in your current host, sorted by memory usage, low-to-high. Usage:
```
MLIST_LOCAL [regex]
```

`CLUSTER_STATS` - Returns statistics about your cluster's nodes.


`DISK_STATS` - Returns disk statistics for a given cube. Usage: 
```
DISK_STATS cube_name
```

`CLIST` - Lists all available cubes in your cluster, sorted by row count. Usage:
```
CLIST [regex]
```

`CLIST_LOCAL` - Lists all available cubes in your current host, sorted by row count. Usage: 
```
CLIST_LOCAL [regex]
```

`LIST_BACKUPS` - Returns all available backups for a given cube. Usage:
```
LIST_BACKUPS cube_name
```

`BRICK_LIST` - Returns a list of active bricks in a given array. Usage: 
```
BRICK_LIST cube_name
```

`NODE_MAP` - Returns a cluster node map.


`WHO_AM_I` - Returns information about the node you're connected to.


`MEMORY` - Returns a footprint of the server's memory usage.


`LIST_TRANSACTIONS` - Lists all active transactions.


`ACCESS_TIME` - Returns the date and time when a given cube was last accessed. Usage:
```
ACCESS_TIME cube_name
```

`DESC_STRING` - Returns a given cube's serialized schema. Usage:
```
DESC_STRING cube_name
```

`LIST_GROUPS` - Returns the current node's groups arranged by memory use. Usage:
```
LIST_GROUPS group_size [sort_field]
```
Where sort_field can be any of the following: group/max_memory/min_memory/avg_memory/first_node/last_node/host


`STATS` - Returns statistics about a given cube. Usage:
```
STATS cube_name [LOCAL]
```

`ANALYZE` - Returns an analysis of a given SELECT statement. Usage:
```
ANALYZE SELECT * FROM cube_name
```

`DEBUG` -  Lets you execute a SELECT statement in debug mode. Usage:
```
DEBUG SELECT * FROM cube_name
```

`LABEL_CHECK` - Checks if labels in a given cube are consistent. Usage:
```
LABEL_CHECK cube_name
```