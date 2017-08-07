Please refer to this [Dummy Data Table](Dummy-Data-Table) for the examples below.

Cubrick's CLI supports most standard SQL query commands, e.g. SELECT * FROM, SELECT WHERE, GROUP BY, etc. You can see more specifically which queries are supported below: 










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





