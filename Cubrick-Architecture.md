# Introduction

This page is for people interested in learning more about how Cubrick works under the hood. This includes a description of the data model as well as the distributed architecture. We present the information assuming you have already read the high-level introduction provided in the Overview.


# Data Model

CBK is a cubrick database instance, composed of many cubes:

<code>CBK = {C<sub>1</sub>, C<sub>2</sub>, C<sub>3</sub>, . . . C<sub>n</sub>}</code>

Each `C` is a cube, and each cube is defined by a 3-tuple:

<code>C<sub>j</sub> = <D<sub>j</sub>, M<sub>j</sub>, B<sub>j</sub>></code>

Where:

<code>D<sub>j</sub></code> denotes the set of dimensions of cube `j`:

<code>D<sub>j</sub> = {d<sub>1</sub>, d<sub>2</sub>, d<sub>3</sub>, . . . d<sub>m</sub>}</code>

And each individual dimension is described by a 4-tuple:

<code>d<sub>d</sub> = <L<sub>d</sub>, Card<sub>d</sub>, Chks<sub>d</sub>, m<sub>d</sub>></code>

Where:  <code>L<sub>d</sub></code> is a set of levels for dimension `d`.

<code>Card<sub>d</sub></code> is the cardinality of dimension `d` (the max number of distinct values allowed.)

<code>Chks<sub>d</sub></code> includes all the disjoint sets of valid values for dimension `d`:

<code>Chks<sub>d</sub> = {chk<sub>1</sub>, chk<sub>2</sub>, chk<sub>3</sub> . . . chk<sub>n</sub>}</code>


and <code>m<sub>d</sub></code> is a function that maps a particular value for dimension `d` to a chunk `chk`.

Meanwhile <code>M<sub>i</sub></code> is a set of metrics associated with cube `i`: 

<code>M<sub>i</sub> = {M<sub>1</sub>, M<sub>2</sub>, M<sub>3</sub>, . . . M<sub>h</sub>}</code>


and finally <code>B<sub>i</sub></code> is a set of bricks that comprises the data in cube `i`.


# Distributed Architecture

## Chunking

In a Cubrick cluster, at cube creation time, you must specify the maximum cardinality and a chunk size for each dimension, as well as the number and data types of metrics. Based on each dimension's chunk size, the cube is segmented into smaller cubes called bricks, which are stored in a hash table.

Each brick contains one array per metric as well as an array to store a value to describe the in-brick coordinates. This value is encoded using Bit Encoded Sparse Structures (BESS). Based on the BESS coordinates and the bid, you can reconstruct a complete cell coordinate while keeping a low memory footprint.

## Inserting/Deleting Brick Data

Adding new cells to a brick means appending data to each array. Deletes are only supported for entire bricks of data; this means that the order in which data is added does not matter.

## Distributed Queries

In a distributed cube, the user must also specify the segmentation clause. This is a subset of the cube's dimensions that dictate the granularity in which the cube's data will be distributed among cluster nodes. A distributed cube also forms larger virtual bricks made up of several smaller bricks. 

During a query, if the query has filters in all the dimensions listed under the segmentation clause, the query will only hit the particular nodes that store the queried data. If there are fewer filters, the query will hit all nodes.




# Query Engine

The query process happens in three steps:

## Step 1: Define The Search Space
-All bricks are evaluated to get the list of local bricks that must be scanned. Based on whether they are inside of, outside of, or intersect with the search space defined by the query filters.

-If the search space fully encompasses the brick, Cubrick scans all cells in the brick.

-If the brick is outside the search space, Cubrick prune's that brick.

-If the brick and the search space intersect, first Cubrick will compare each cell against the search filter to decide whether or not to prune the brick, then acts accordingly.

-Scanning bricks that intersect a query space is the more burdensome task for Cubrick, but it happens much less frequently.

## Step 2: Generate The Partial Results
-First, Cubrick distributes queries among cluster nodes based on the querys' filters.

-Then, on each node, queries are assigned to worker threads, these threads scan then merge the results into a single partial result.

## Step 3: Aggregate Partial Results
-Partial results are aggregated as a single result and returned to the user. This is a linear operation and can be done in parallel.