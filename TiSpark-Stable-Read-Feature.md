> Stale Read is a feature that can read historical versions of data stored in TiKV

## Feature
- TiSpark Provides Stale Read in session level
- Stale Read can read not only the historical data but also the historical schema
- Stale read only affects Spark-SQL. DataSource API will not be affected, such as `df.write` and `spark.read`

## New configuration
TiSpark support stale read with a new configuration `spark.tispark.tidb_snapshot`, this configuration accepts TSO (Timestamp Oracle) and DateTime. 
- The data type of the configuration is text
- TSO is a globally unique time service, which is obtained from PD
- The acceptable DateTime format is "2016-10-08 16:45:26.999". Generally, the DateTime can be set using second precision. for example, "2016-10-08 16:45:26"
- The configuration better meet this condition `${now} - ${spark.tispark.tidb_snapshot} + ${sql execution time}) < ${GC lifetime}`, or you may get unexception data

## Limitation
- We suggest you don't use DML with stale read, for they need current schema rather than historical schema
- Stale read is not thread safety in a SparkSession, but you can execute SELECT statement concurrently in different SparkSession







## How to use
#### use with config
- config `spark.tispark.tidb_snapshot` in spark-default.conf 
- or you can config when you submit application `spark-submit --conf spark.tispark.tidb_snapshot="2016-10-08 16:45:26"`
#### use with java/scala code
you can config `spark.tispark.tidb_snapshot` with different timestamp before every SQL to read different snapshot

To quit stale read, just config with `spark.conf.unset("spark.tispark.tidb_snapshot")` or `spark.conf.set("spark.tispark.tidb_snapshot", "")`
```
spark.conf.set("spark.tispark.tidb_snapshot", "2021-02-01 00:00:05")
spark.sql("select * from test.t")

spark.conf.set("spark.tispark.tidb_snapshot", "2021-02-01 00:00:10")
spark.sql("select * from test.t")

spark.conf.set("spark.tispark.tidb_snapshot", "")
spark.sql("select * from test.t")
```
