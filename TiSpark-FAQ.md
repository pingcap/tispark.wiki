## 【Error】Batch scan are not supported / Table does not support reads
It may occurs when you forget to configure the following configuration
```
spark.sql.extensions  org.apache.spark.sql.TiExtensions
spark.tispark.pd.addresses  ${your_pd_adress}
```

## How to upgrade from Spark 2.1 to Spark 2.3/2.4
For the users of Spark 2.1 who wish to upgrade to the latest TiSpark version on Spark 2.3/2.4, download or install Spark 2.3+/2.4+ by following the instructions on [Apache Spark Site](https://spark.apache.org/downloads.html) and overwrite the old spark version in `$SPARK_HOME`.