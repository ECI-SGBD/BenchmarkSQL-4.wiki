# Postgres

To run a benchmark in Postgres from Linux / MacOS, using the default configuration:

    mvn ; cd target/run ; ./runBenchmark postgres/postgres.properties ; cd ../.. ; cat target/run/benchmark.log

# Db2

To run a benchmark in Db2 form Windows, using the default configuration:

```
mvn
cd target\run
runBenchmark db2\db2.properties
cd ..\..
notepad target\run\benchmark.log
```