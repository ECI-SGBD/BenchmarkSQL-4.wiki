# Postgres

To run a benchmark in Postgres from Linux / MacOS, using the default configuration:

    mvn ; 
    cd target/run ; 
    ./runSQL postgres/postgres.properties postgres/sqlTableCreates.sql ; 
    ./runLoader postgres/postgres.properties numWarehouses 1 ;
    ./runSQL postgres/postgres.properties postgres/sqlIndexCreates.sql
    ./runBenchmark postgres/postgres.properties ; 
    ./runBenchmark postgres/postgres.properties ; 
    cd ../.. ;
    cat target/run/benchmark.log

# Db2

To run a benchmark in Db2 form Windows, using the default configuration:

```
mvn
cd target\run
runBenchmark db2\db2.properties
cd ..\..
notepad target\run\benchmark.log
```