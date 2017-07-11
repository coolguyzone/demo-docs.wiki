Here you will find descriptions of some addition CQL commands that will help you manage your Cubrick cluster and cubes.

# Navigating CQL

`HELP` - Displays the CQL help menu. 

`QUIT` - Exits the CQL command line. `EXIT` will also work.

`CONNECT` - Connect to a different tier. Usage:
```
CONNECT [cluster_name|host:port]
```

`SHOW` - Shows all CQL runtime options and their current values.

`SET` - Sets a CQL runtime option to 'true'. Usage:
```
SET option_name
```

`UNSET` - Sets a CQL runtime option to 'fasle'. Usage:
```
UNSET option_name
```


# Retrieving Info

`EXPORT_ALL` - Returns the schema for every cube in your cluster.

`LIST` - Returns all available cubes in your cluster. Usage:
```
LIST [regex]
```

`LIST_LOCAL` - Returns all available cubes in your current host. Usage:
```
LIST_LOCAL [regex]
```

`LABELS` - Returns a list of all the labels for a given dimension in a given cube. Usage:
```
LABELS cube_name dimension_name
```

`EXPORT` - Returns a detailed schema for a given dimension in a given cube. Usage:
```
EXPORT cube_name
```

`DESCRIBE` = Returns a smaller, nicely-formatted schema for a given cube. Usage:
```
DESCRIBE cube_name
```

`MLIST` - Lists all available cubes in your cluster, sorted by memory usage, low-to-high. Usage:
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

