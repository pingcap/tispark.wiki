## Use TiSpark >= 2.5
> Take the use of spark-shell for example, make sure you have deployed Spark and [getted the TiSpark](https://github.com/pingcap/tispark/wiki/Getting-TiSpark)

### Start spark-shell
TO use Tispark in spark-shell

1. Add the following configuration in `spark-defaults.conf`
```
spark.sql.extensions  org.apache.spark.sql.TiExtensions
spark.tispark.pd.addresses  ${your_pd_adress}
spark.sql.catalog.tidb_catalog  org.apache.spark.sql.catalyst.catalog.TiCatalog
spark.sql.catalog.tidb_catalog.pd.addresses  ${your_pd_adress}
```
2. Start spark-shell with the --jars option

```
spark-shell --jars tispark-assembly-{version}.jar
```

### Get TiSpark version
`spark.sql("select ti_version()").collect`


### Read with TiSpark
You can use Spark SQL to read from TiKV
```scala
spark.sql("use tidb_catalog")
spark.sql("select count(*) from ${database}.${table}").show
```

### Write with TiSpark
You can use Spark DataSource API to write to TiKV and guarantees ACID(INSERT statement is not supported yet)

```scala
val tidbOptions: Map[String, String] = Map(
  "tidb.addr" -> "127.0.0.1",
  "tidb.password" -> "",
  "tidb.port" -> "4000",
  "tidb.user" -> "root",
  "spark.tispark.pd.addresses" -> "127.0.0.1:2379"
)

val customerDF = spark.sql("select * from customer limit 100000")

customerDF.write
.format("tidb")
.option("database", "tpch_test")
.option("table", "cust_test_select")
.options(tidbOptions)
.mode("append")
.save()
```
See [here](https://github.com/pingcap/tispark/blob/master/docs/datasource_api_userguide.md) for more details.

### Delete with TiSpark
You can use Spark SQL to delete from TiKV (Tispark master support)

```
spark.sql("use tidb_catalog")
spark.sql("delete from ${database}.${table} where xxx").show
```
See [here](https://github.com/pingcap/tispark/blob/master/docs/delete_userguide.md) for more details.

## Use TiSpark 2.4.x
> Take the use of spark-shell for example

### Start spark-shell
TO use Tispark in Spark shell

1. Add the following configuration in `spark-defaults.conf`
```
spark.sql.extensions  org.apache.spark.sql.TiExtensions
spark.tispark.pd.addresses  ${your_pd_adress}
```
2. Start spark-shell with the --jars option

```
spark-shell --jars tispark-assembly-{version}.jar
```

### Get TiSpark version
`spark.sql("select ti_version()").collect`

### Read with TiSpark
You can use Spark SQL to read from TiKV
```scala
spark.sql("select count(*) from ${database}.${table}").show
```

### Write with TiSpark
You can use Spark DataSource API to write to TiKV and guarantees ACID(INSERT statement is not supported yet)

```scala
val tidbOptions: Map[String, String] = Map(
  "tidb.addr" -> "127.0.0.1",
  "tidb.password" -> "",
  "tidb.port" -> "4000",
  "tidb.user" -> "root",
  "spark.tispark.pd.addresses" -> "127.0.0.1:2379"
)

val customerDF = spark.sql("select * from customer limit 100000")

customerDF.write
.format("tidb")
.option("database", "tpch_test")
.option("table", "cust_test_select")
.options(tidbOptions)
.mode("append")
.save()
```
See [here](https://github.com/pingcap/tispark/blob/master/docs/datasource_api_userguide.md) for more details.