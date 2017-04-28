The Spark ECS library works with SparkR by providing a data source that produces a `SparkDataFrame`.  There are a few ways to create a data frame for a given bucket, discussed in the following sections.

## Using `read.df`
The `read.df` function ([ref](http://spark.apache.org/docs/latest/api/R/read.df.html)) reads in a dataset from a data source as a `SparkDataFrame`.  Use the `s3` data source to access a bucket's metadata.

For example:
```r
# create a SparkDataFrame for the bucket
df <- read.df(NULL, "s3", bucket = "<name>", endpoint = "<ECS address>", identity = "...", secretKey = "...")

# print the schema of the frame for illustration purposes
printSchema(df)

# Filter the bucket to show objects with metadata 'myinteger' greater than 0
head(filter(df, df$myinteger > 0))
```

More information in the [SparkR documentation](http://spark.apache.org/docs/latest/sparkr.html#from-data-sources).

## Using Spark SQL
Spark SQL supports DDL commands to register a temporary table based on a data source.  For example, the below registers a bucket as a table called `bucket1`.  The table may then be used in subsequent SQL statements.

```r
sql("
  CREATE TEMPORARY VIEW bucket1
  USING s3
  OPTIONS (
    bucket '...',
    endpoint '...',
    identity '...',
    secretKey '...'
  )")

df <- sql("SELECT * FROM bucket1 WHERE myinteger > 0")
``` 

Note that the `tableToDF` function ([ref](http://spark.apache.org/docs/latest/api/R/tableToDF.html)) may also be used to create a `SparkDataFrame` directly:
```
df <- tableToDF("bucket1")
```
