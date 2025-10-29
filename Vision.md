This is a very mature library already, and not much evolvement is needed.

## Support for Spark 3.x

Right now the library is build against Spark 2.4.x. The next major version of Spark 3.x has been out for some time already. Version 4.x is on the horizon. It would be great to have the library updated to be sure to support Spark 3.x perhaps 4.x as well.

## Extracting `ErrorHandling` into a separate library

The `ErrorHandling` capability within _spark-commons_ is rather specific, isolated and generic enough to be extracted into a separate library. That would make it easier to integrate into other projects and evolve independently.


## spark-functions-ex library

The idea is to create an extension library for _spark-functions_ that would contain additional functions that are not part of the core library. These functions would be more specialized, perhaps targeting specific use cases or data types. Some existing functions from _spark-commons_, namely from the [`za.co.absa.spark.commons.sql.functions`](https://github.com/AbsaOSS/spark-commons/blob/master/spark-commons/src/main/scala/za/co/absa/spark/commons/sql/functions.scala) and [`za.co.absa.spark.commons.implicits.ColumnImplicits`](https://github.com/AbsaOSS/spark-commons/blob/master/spark-commons/src/main/scala/za/co/absa/spark/commons/implicits/ColumnImplicits.scala), could be moved into this new library.
