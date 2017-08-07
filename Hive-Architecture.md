
# Client

* Any generic SQL client which can use JDBC (e.g. DBeaver)
* Many BI tools (e.g: Tableaux)
* beeline is a cli tool (included in Hive)

# Server

* Hiveserver2 Interactive

The client connects to this server (through JDBC connection).

# Metastore

Metadata is stored here, in fact it is a usual RDBMS (e.g. MySQL, PostgreSQL, Oracle).

Note that it is under developement that Hive would be able to use HBase as Metastore. 

# HDFS

Data is basically stored on HDFS. Databases, tables and partitions of tables are represented as folders and the data of the tables are files in these folders.

# Exectution

Exectued on YARN (the resource and execution management component of Hadoop ecosystem). The exection engine can be

* Tez: this is supported by HPD
* MR: still works, but it is not suggested, very slow and this will be deprecated
* Spark

If the execution mode is LLAP then Hive will able to serve sub-second queries. For certain analytical queries this is a huge performance improvement. 
(For ETL type long running queries it is not relevant)

