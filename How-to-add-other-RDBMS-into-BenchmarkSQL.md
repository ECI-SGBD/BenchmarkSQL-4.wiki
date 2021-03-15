These are the instructions to add a new RDBMS as part of BenchmarkSQL.

# `run` directory

You should create a new directory for the RDBMS under `run` directory.
You can copy the files from Postgres and modify them according to your database.

# Files under `run` directory

You should have a generic properties file to connect to your RDMBS.
This should not have any specific name (server name, username, database name), in order to be easily adapted to any other environment.
You should adapt all the sql files, for the generic syntax; however, you should not include specific tunning.
Probably, the SQL files from Postgres will work from the beginning in any other RDBMS, as this is SQL-92; however, make sure they work in your RDBMS before commiting.

# `lib` directory

You should include the JDBC driver in this directory.
Also, you can include the driver in the `pom.xml` file for Maven.

# Instructions file

In the root directory, you should include a text file (in Markdown format) describing the process to run BenchmarkSQL with your RDBMS.
These instructions should be for generic process, and not something customized for a specific environment.

# Wiki

In you want, you can create a new entry in the wiki describing the customized process you did, and the obtained results in a given infrastructure.
Describing all of this, gives the opportunity to others tune forward your RDBMS.
For example, you can list the elements to take into account to tune, including disk configuration, memory adjustment or processor usage.

# Testing in IDE

Also, you can test the scripts in your Java IDE. These are Eclipse examples (For running Db2 in Windows):

* Create tables.

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runSQL-1.PNG)
![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runSQL-2.PNG)

* Generate or load data.

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runLoader-1.PNG)
![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runLoader-2.PNG)

* Run benchmark.

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runBenchmark-1.PNG)
![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/master/docs/runBenchmark-2.PNG)