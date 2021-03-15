In order to add a new database, you should follow the steps described at:

[`HOW-TO-ADD-RDBMS.md`](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/HOW-TO-ADD-RDBMS.md)

You should create a directory under `run`, and copy the files from other database.
Postgres could be a good example.

Also, you can test the scripts in your Java IDE. These are Eclipse examples (For running Db2 in Windows):

* Create tables.

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/docs/runSQL-1.PNG)
![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/docs/runSQL-2.PNG)

* Generate or load data.

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/docs/runLoader-1.PNG)
![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/docs/runLoader-2.PNG)

* Run benchmark.

![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/docs/runBenchmark-1.PNG)
![](https://github.com/ECI-SGBD/BenchmarkSQL-4/blob/8ef598c4de70bf0309a3834d7ba6b23de33d852e/docs/runBenchmark-2.PNG)