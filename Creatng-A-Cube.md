# Create Statements

## Synopsis
```
CREATE [ LOCAL | TEMPORARY ] cube_name [ dimensions_list ] ( metric_list ) [ with [ ROLLUP | EXTENDED_BID ] ]
```

## Description

`LOCAL` - Use this if you want to store a cube locally in the node where you executed the call. If you don't set it as local, it will be distributed by default.

`COMPRESS` - use this if you want this cube to be compressed.

`REPLICATED` - Use this if you want every insertion request forwarded to nodes you can specify in the 'array.nodes' list.

`ROLLUP` - Use this to periodically rollup your data.

`EXTENDED_BID` - Use this option for cubes that will have very high cardinality, this will support an arbitrary number of bricks.

`d1, d2...dn` are the names of the dimensions of the cube.

`card` is the cardinality of each dimension and `bricksize` is, as you would expect, the size of each brick.

### The schema for `dimensions_list`:

```
[
  d1 card:bricksize [LABELED] [DATE] [HIERARCHICAL] [TIME_BUCKET] [HAS_NULL],
  d2 card:bricksize [LABELED] [DATE] [HIERARCHICAL] [TIME_BUCKET] [HAS_NULL],
  . . . dn card:bricksize [ LABELED ] [DATE] [HIERARCHICAL] [TIME_BUCKET] [HAS_NULL]
  ]
```

### Optional Parameters For Dimensions:

`LABELED` - use this if your dimension stores strings (e.g. you are tracking names, nationalities, or something else that can't be measured with numbers)

`DATE` - use this if you want your dimension to store dates. you can also add 'START_DATE YYYY-MM-DD' if you want to specify a specific starting date.

`HIERARCHICAL` - use this for a hierarchical dimension. If you do, you also must add a 'PARENT_NAME' parameter.

`TIME_BUCKET` - use this if you want your dimension to store data in time buckets using the 'HH:mm' format.

`HAS_NULL` - use this parameter if your dimension can store null values. 

### Supported Data Types For Dimensions:
* Integers
* strings

### Schema for `metrics_list` is:

```
( 
  m1 [ type | INTEGER ] ,
  m2 [ type | INTEGER ] [ LABELED ],
  . . . mn [ type | INTEGER ] [ LABELED ]
 )
```

### Supported Data Types For Metrics:

* Signed Integers
  * uint8, uint16, uint32, uint64
* Unsigned Integers
  * int8, int16, int32, int64
* Strings
* Arrays
* Vector Maps
* Floats
* Doubles
* HyperLogLogs

## Example

For our dummy cube, the create statement would be as follows:

```
CREATE LOCAL cube chess [
                         nationality 200:4 labeled,
                         gender 2:1 labeled,
                         age 100:10
                         ] 
                        (
                         name string, 
                         match_wins, 
                         time_wins,
                         match_losses, 
                         time_losses, 
                         draws
                         );
```

Where 'chess' is the name of the cube, 'nationality', 'gender', and 'age' are dimensions of the cube and 'name', 'match_wins', 'time_wins', etc. are metrics. 

The first value in the dimension array ('200' in the first dimension above) represents the cardinality of that dimension (the maximum unique values, we chose 200 because there are around 200 possible countries on earth). The second value in the dimension array ('4' in the first dimension above) represents the brick size of that dimension. The brick size is how many pieces of data are stored in each brick, in other words, how many different intersections of the dimension with a metric are stored in each brick.  
  
  
  
  
  
  