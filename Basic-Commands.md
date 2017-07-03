Please refer to this [Dummy Data Table](Dummy-Data-Table) for the examples below.

Cubrick's CLI supports most standard SQL query commands, e.g. SELECT * FROM, SELECT WHERE, GROUP BY, etc. You can see more specifically which queries are supported below: 

# Create Statements

## Synopsis
```
CREATE [LOCAL] [COMPRESS] [REPLICATED] [ROLLUP] [EXTENDED_BID] cube name [
  d1 card:bricksize [LABELED] [DATE] [HIERARCHICAL] [TIME_BUCKET] [HAS_NULL],
  d2 card:bricksize [LABELED] [DATE] [HIERARCHICAL] [TIME_BUCKET] [HAS_NULL],,
  . . . dn card:bricksize [ LABELED ] [DATE] [HIERARCHICAL] [TIME_BUCKET] [HAS_NULL], 
  ]

  ( m1 [ type | INTEGER ] ,
  m2 [ type | INTEGER ] [ LABELED ],
  . . . mn [ type | INTEGER ] [ LABELED ] )
}
```

## Description

`LOCAL` - Use this if you want to store a cube locally in the node where you executed the call. If you don't set it as local, it will be distributed by default.

`COMPRESS` - use this if you want this cube to be compressed.

`REPLICATED` - Use this if you want every insertion request forwarded to nodes you can specify in the 'array.nodes' list.

`ROLLUP` - Use this to periodically rollup your data.

`EXTENDED_BID` - Use this option for cubes that will have very high cardinality, this will support an arbitrary number of bricks.

`d1, d2...dn` are the names of the dimensions of the cube.

`card` is the cardinality of each dimension and `bricksize` is, as you would expect, the size of each brick.

Optional Parameters For Dimensions:

`LABELED` - use this if your dimension stores strings (e.g. you are tracking names, nationalities, or something else that can't be measured with numbers)

`DATE` - use this if you want your dimension to store dates. you can also add 'START_DATE YYYY-MM-DD' if you want to specify a specific starting date.

`HIERARCHICAL` - use this for a hierarchical dimension. If you do, you also must add a 'PARENT_NAME' parameter.

`TIME_BUCKET` - use this if you want your dimension to store data in time buckets using the 'HH:mm' format.

`HAS_NULL` - use this parameter if your dimension can store null values. 

