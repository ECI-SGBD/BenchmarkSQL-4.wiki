# Postgres

To run a benchmark in Postgres from Linux / MacOS, using the default configuration:

    mvn ; cd target/run/postgres ; ./runBenchmark postgres.properties ; cd ../../.. ; cat target/run/postgres/benchmark.log

# Db2

To run a benchmark in Db2 form Windows, using the default configuration:

```
mvn
cd target\run\db2
runBenchmark db2.properties
cd ..\..\..
notepad target\run\db2\benchmark.log
```