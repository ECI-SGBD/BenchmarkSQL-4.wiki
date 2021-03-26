These are the instructions to add a new RDBMS as part of BenchmarkSQL.

# `run` directory

You should create a new directory for the RDBMS under `run` directory.
You can copy the files from myRDBMS and modify them according to your database.

# Files under `run` directory

## Properties file

You should have a generic properties file to connect to your RDMBS.
This should not have any specific name (server name, username, database name), in order to be easily adapted to any other environment.
The properties file should have the following key/values:

* driver
* conn
* user
* password

The database should accept transactions, because BenchmarkSQL sets autocommit to false.

### Optional properties

These are other properties

* terminator - (Optional) This is the statement terminator, when a different to semi-colon is used.
* schema - (Optional) Name of the schema.
Could be empty for database that do not support schemas.
If not specified, "benchmarksql" is used.

### Other properties

* warehouses - Quantity of warehouse.
* terminals - Quantity of terminals per warehouse.
* runTxnsPerTerminal - Quantity of transactions per terminal.
When the benchmark is for quantity, not time.
* runMins - Quantity of minutes of execution.
When the benchmark is for x minutes, no quantity of transactions.
* limitTxnsPerMin - Number of total transactions per minute.

The following five values must add up to 100.
The default percentages of 45, 43, 4, 4 & 4 match the TPC-C spec.

* newOrderWeight - Percentage of transactions to be for new orders.
* paymentWeight - Percentage of transactions to be for payment.
* orderStatusWeight - Percentage of transactions to query the status of the order.
* deliveryWeight - Percentage of transactions for delivery.
* stockLevelWeight - Percentage of transactions to query the stock level.

## SQL files

You should adapt all the sql files, for the generic syntax; however, you should not include specific tunning.
The SQL files from myRDBMS will work from the beginning in any other RDBMS, as this is SQL-92.

# Maven pom.xml

You could include the driver in the `pom.xml` file for Maven, if the driver is available from Maven Central repository.
Otherwise, you should include it in the `lib` directory.

# Instructions file

In the `docs` directory, you should include a text file (in Markdown format) describing the process to run BenchmarkSQL with your RDBMS.
These instructions should be for generic process, and not something customized for a specific environment.

# Wiki

In you want, you can create a new entry in the wiki describing the customized process you did, and the obtained results in a given infrastructure.
Describing all of this, gives the opportunity to others tune forward your RDBMS.
For example, you can list the elements to take into account to tune, including disk configuration, memory adjustment or processor usage.

# Testing in IDE

Also, you can test the scripts in your Java IDE.
These are Eclipse examples, for running Db2 in Windows.
For your specific RDBMS you will replace db2 with appropriate name:

* Create tables.

Put a name like:

    1-runSQL-CreatTables

You use this class:

    com.github.benchmarksql.ExecJDBC

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runSQL-1.PNG)

And these properties:

    numWarehouses 1

    -Dprop=run/db2/db2.properties -DcommandFile=run/db2/sqlTableCreates.sql

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runSQL-2.PNG)

* Generate or load data.

Put a name like:

    2-runLoader

You will use this class:

    com.github.benchmarksql.LoadData

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runLoader-1.PNG)

With these properties:

    -Dprop=run/db2/db2.properties

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runLoader-2.PNG)

* Run benchmark.

Use a name like:

    3-RunBenchmark

This uses this class:

    com.github.benchmarksql.jtpcc.jTPCC

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runBenchmark-1.PNG)

With these properties:

    -Dprop=run/db2/db2.properties

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runBenchmark-2.PNG)