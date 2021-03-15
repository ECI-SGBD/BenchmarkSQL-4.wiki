# Tunning

In order to tune Db2, you can do this:

* Group tables in different tablespaces.
You can even create a tablespace per table.
* Create several bufferpool for a set of tablespaces.
Big tables in some bufferpool.
Small tables in another one.
* Automatic storage activated.
You can even create storage groups according to the disks you have (when using disks with different characteristics.)
* Create extra indexes.
Modify current indexes to include columns.
* Change the properties of the table;
  * Append only.
  * Change the percentage of free space per page.
* Analyze the access plan.
You can also override the access plan by creating a profile.

# Results

These are the results from Db2

## 1 warehouse

