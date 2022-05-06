## 【Error】Batch scan are not supported / Table does not support reads
It may occurs when you forget to configure the following configuration
```
spark.sql.extensions  org.apache.spark.sql.TiExtensions
spark.tispark.pd.addresses  ${your_pd_adress}
```