To load data into our sample cube using comma separated values (CSV), the command is as follows:

```
load chess;
Polish,M,23,Alexander Krovitzky,8,7,3,1,2
Israeli,M,33,Avi Davidovich,12,5,2,0,3
[etc]
```

After pasting your data, press 'CTRL-D' to load it into the cube. Once the data is loaded, we should be able to see the whole table with a `SELECT` statement, just like any SQL database:

`SELECT * FROM chess;`