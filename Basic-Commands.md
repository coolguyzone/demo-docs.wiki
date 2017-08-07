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
  
  
  
  
  
  








# Select Queries

## Synopsis

```
SELECT [ DISTINCT ] projecion_expr_list [, ...]
[ FROM from_item [, ...] ]
[ WHERE condition ]
[ GROUP BY grouping_element [, ...] ]
[ HAVING condition]
[ ORDER BY expression [, ...] ]
[ LIMIT [ count | ALL ] ]
[ OFFSET count ]
```



## Example

For example in our dummy table, you could select all female players with 10 or more match wins:

`SELECT * FROM chess WHERE gender = 'F' HAVING match_wins > 9;`

Or to select only the first 5 male chess players in alphabetical order:

`SELECT * FROM chess WHERE gender = 'M' ORDER BY name LIMIT 5;`

# Insert Statements

## Synopsis

`INSERT INTO table_name [ ( column [, ... ] ) ] query`



# Example

For example if you had a second cube called new_chess_players and you wanted to insert all the rows from that cube into our dummy table, the command would be as follows:

`INSERT INTO chess SELECT * FROM new_chess_players;`

# Delete Statements

## Synopsis

`DELETE FROM cube_name [, ...] [WHERE]`

## Description

Deletes are only supported if you are deleting entire bricks of data. So if you are just trying to delete rows that match a given WHERE clause, the delete will likely get rejected unless the dimension are filtering for has a cardinality of 1. If you don't specify a WHERE, you will simply delete all the rows in the cube.


## Example
To delete every row from our 'chess' cube:

`DELETE FROM chess;`


# Swap Statements

## Synopsis

`SWAP cubes name, name`



## Example

If you wanted to swap the rows of the cubes named chess with the rows of the cube new_chess_players, the command would be:

`SWAP cubes chess, new_chess_players;`



# Alter Statements

## Synopsis
`ALTER cube name RENAME TO name`



## Example
To change the name of the cube new_chess_players to be old_chess_players the command would be: 

`ALTER cube new_chess_players RENAME TO old_chess_players;`


# Joins

## Synopsis

```
SELECT cube1.dimension
FROM cube1
INNER JOIN cube2
ON cube1.dimension - cube2.dimension
```
## Description

Currently joins are only supported on dimensions. These must be inner-joins and cannot be performed on labeled dimensions. 


##Example

The only non-labeled dimension in our dummy table is age. If we had two cubes that both used this age dimension, we could do an inner join like so:

`SELECT chess.age FROM chess INNER JOIN chess2 ON chess.age = chess2.age`





