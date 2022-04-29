## Environment
```
Machine * 2
* CPU: 48c
* Memory: 187G

TiDB v6.0.0: 3 TiKV

Spark v3.1.3: Local Mode

the first machine run 2 TiKV, the second machine run 1 TiKV and 1 spark
```

## Data
Load 50G TPC-DS Data to TiDB. See [here](https://github.com/lobshunter/tidb-bench/tree/py-tpcds/tpcds) for the detail of data load

## Query
Some queries are not compatible with Spark SQL
- change all the `date_add(start_date, interval 30 day)` to `date_add(start_date, 30)`
- change alias from 'name' to \`name\`

## Select BenchMark
Execute 99 TPC-DS query on 50G Data
|         storage    | total time(s)       |
| ------------------ | ------------------  |
| TiSpark on TiKV    | 7504                |
| TiSpark on TiFlash | 2928 (Q5 Fail)      | 
