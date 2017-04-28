
## Getting Started

Prerequisites:
 - R ([download instructions](https://cran.r-project.org/))
 - Spark 2.x
 - EMC ECS 3.x

Launch the SparkR shell with an additional package, the Spark ECS library:
```
# cd $SPARK_HOME
$ bin/sparkR --packages com.emc.ecs:spark-ecs-s3_2.11:1.4.1
```

## Using

The Spark ECS library works with SparkR by providing a data source that produces a SparkDataFrame.  There are a few ways to create a data frame for a given bucket, discussed in the following sections.

### Using `read.df`
The `read.df` function ([ref](http://spark.apache.org/docs/latest/api/R/read.df.html)) reads in a dataset from a data source as a SparkDataFrame.  Use the `s3` data source to access a bucket's metadata.  For example:
```r
# create a SparkDataFrame for the bucket
df <- read.df(NULL, "s3", bucket = "<name>", endpoint = "<ECS address>", identity = "...", secretKey = "...")

# print the schema of the frame for illustration purposes
printSchema(df)

# Filter the bucket to show objects with metadata 'myinteger' greater than 0
head(filter(df, "myinteger > 0"))
```

More information in the [SparkR documentation](http://spark.apache.org/docs/latest/sparkr.html#from-data-sources).

### Using Spark SQL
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

The `tableToDF` function ([ref](http://spark.apache.org/docs/latest/api/R/tableToDF.html)) may be used to create a SparkDataFrame directly from a table name: 
```r
df <- tableToDF("bucket1")
```

Conversely, the `createOrReplaceTempView` function ([ref](http://spark.apache.org/docs/latest/api/R/createOrReplaceTempView.html)) may be used to register an already-defined SparkDataFrame as a temporary table.
```r
createOrReplaceTempView(df, "bucket1")
sql("SELECT * FROM bucket1 WHERE ...")
```