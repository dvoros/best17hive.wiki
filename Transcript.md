# Basic SQL

Hive speaks an sql dialect which feels to be very similar to mysql at first...

## Creating your own database

```sql
-- Let's see what we've got here!
SHOW DATABASES;

-- Create a database where you'll store your tables. We'll refer to this as `myname`.
CREATE DATABASE myname;

-- Be careful not to disturb others. It's quite simple to drop a database:
DROP DATABASE yourname CASCADE;

-- Recreate what we've just dropped
CREATE DATABASE myname;

-- From now on, we'll be using our own `myname` database.
USE myname;

-- It should be empty. (unless your name is *default*) 
SHOW TABLES;
```

# Some basic SQL

Let's create two tables.
```sql
CREATE TABLE books(id INT, title STRING, author_id INT);
CREATE TABLE authors(id INT, name STRING);

-- Now make up some authors and books.

INSERT INTO authors VALUES
  (1, 'J. K. Rouling'),
  (2, 'J. R. R. Jr. R. C. S. Tolkien'),
  (3, 'Steven Hawkings'),
  (4, 'Virginia Woolf');

INSERT INTO books VALUES
  (10, 'The Hobbit', 2),
  (20, 'The Ring', 2),
  (30, 'The return of the Ring', 2),
  (40, 'The return of the Hobbit', 2),
  (50, 'Fantastic Quiddtich Players and Where toFind Them', 1),
  (60, 'Adventures of the young Dumbledore', 1),
  (70, 'A Brief History of Time', 3),
  (80, 'Extremly Brief History of Time', 3),
  (90, 'Even Shorter History of Time', 3),
  (100, 'Star Wars MMXLIV', 5);

-- Some simple selects:

SELECT * FROM authors;
SELECT COUNT(*) FROM authors;
SELECT * FROM books;
SELECT COUNT(*) FROM books;

SELECT * FROM books WHERE id = 10;
SELECT * FROM books WHERE author_id = 2;
SELECT COUNT(*), author_id FROM books GROUP BY author_id;

-- You can use subqueries,

SELECT COUNT(*) FROM
  (SELECT COUNT(*) c, author_id FROM books GROUP BY author_id) t;
```

Joining
```sql
SELECT a.name, b.title FROM books b JOIN authors a ON b.author_id = a.id;
```

Other join types
```sql
SELECT a.name, b.title FROM books b LEFT OUTER JOIN authors a ON b.author_id = a.id;
SELECT a.name, b.title FROM books b RIGHT OUTER JOIN authors a ON b.author_id = a.id;
SELECT a.name, b.title FROM books b FULL OUTER JOIN authors a ON b.author_id = a.id;
SELECT a.name, b.title FROM books b INNER JOIN authors a ON b.author_id = a.id;

SELECT a.name, b.title FROM books b, authors a WHERE b.author_id = a.id;
```

Do some grouping:
```sql
SELECT a.name, COUNT(*) c
  FROM books b, authors a
  WHERE b.author_id = a.id
  GROUP BY b.author_id, a.name;

SELECT a.name, COUNT(*) c
  FROM books b, authors a
  WHERE b.author_id = a.id
  GROUP BY b.author_id, a.name ORDER BY c;

SELECT a.name, b.title
  FROM books b, authors a
  WHERE b.author_id = a.id AND a.name='J. K. Rouling';

SELECT a.name, COUNT(*) c
  FROM books b, authors a
  WHERE b.author_id = a.id
  GROUP BY b.author_id, a.name HAVING c >=3 ;
```

https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL

# Storage on HDFS

Let's return to creating databases and tables. How are tables stored?

```sql

CREATE TABLE t1(id INT);

INSERT INTO t1 VALUES (11), (22), (33);
INSERT INTO t1 VALUES (44), (55);
INSERT INTO t1 VALUES (66), (77);
```

Let's take a look at HDFS:

```bash
hdfs dfs -ls /hive/warehouse/...
hdfs dfs -cat ...
```

With more data types and custom delimiters:

```sql
CREATE TABLE t2 (id INT, name STRING, salary DOUBLE);
INSERT INTO t2 VALUES (1, 'aaa', 2.3), (2, 'bbb', 1000000000);

CREATE TABLE t3 (id INT, name STRING, salary DOUBLE)
ROW FORMAT DELIMITED FIELDS TERMINATED BY '|';
INSERT INTO t3 VALUES (1, 'aaa', 2.3), (2, 'bbb', 1000000000);
```

Be careful though!

```sql
INSERT INTO t3 VALUES (1, 'vvv|bbb', 2.3), (2, 'bbb', 1000000000);
```

# Metadata

Let's take a look at what do we know about a table:

```sql
SHOW DATABASES;

SHOW TABLES;

DESCRIBE tpcds.customer;

DESCRIBE EXTENDED tpcds.customer;

DESCRIBE FORMATTED tpcds.customer;

SHOW CREATE TABLE t1;
```

# Partitioning

With partitions you can split your tables into partitions based on some columns.
To improve performance and make tables easier to manage, Hive tables are almost
always partitioned.

#### Creating a partitioned table

```sql
SELECT COUNT(*) FROM tpcds.customer WHERE c_birth_month=2;

CREATE TABLE c2(c_customer_sk bigint) PARTITIONED BY (c_birth_month INT);

SELECT * FROM c2;

DESCRIBE c2;
```

#### Insert data into a partitioned table

```sql
INSERT INTO TABLE c2 PARTITION (c_birth_month=1) VALUES (111), (222), (333);
INSERT INTO TABLE c2 PARTITION (c_birth_month=2) VALUES (1), (2);
INSERT INTO TABLE c2 PARTITION (c_birth_month=3) VALUES (444), (555);

SELECT * FROM c2;
```

#### Populating a partitioned table

Load data to this table from the TPCDS table:

```sql
INSERT OVERWRITE TABLE c2 PARTITION (c_birth_month=1)
  SELECT c_customer_sk FROM tpcds.customer WHERE c_birth_month=1;

INSERT INTO table c2 PARTITION (c_birth_month=2)
  SELECT c_customer_sk FROM tpcds.customer WHERE c_birth_month=2;

INSERT INTO TABLE c2 PARTITION (c_birth_month=3)
  SELECT c_customer_sk FROM tpcds.customer WHERE c_birth_month=3;
```

The values 1, 111, 444 are not in tpcds.customer...
```sql
SELECT COUNT(*) FROM tpcds.customer WHERE c_customer_sk IN (1,111,444);
```

Will this query return anything?
```sql
SELECT * FROM c2 WHERE c_customer_sk IN (1,111,444);
```

#### Removing data from a partitioned table
```sql
TRUNCATE TABLE c2;
SHOW PARTITIONS c2;
ALTER TABLE c2 DROP PARTITION (c_birth_month=1);
SHOW PARTITIONS c2;
ALTER TABLE c2 DROP PARTITION (c_birth_month!=1);
SHOW PARTITIONS c2;
```

#### Multiple inserts (Hive extension)

```sql
FROM tpcds.customer
INSERT OVERWRITE TABLE c2 PARTITION (c_birth_month=1) SELECT c_customer_sk
INSERT OVERWRITE TABLE c2 PARTITION (c_birth_month=2) SELECT c_customer_sk
INSERT OVERWRITE TABLE c2 PARTITION (c_birth_month=3) SELECT c_customer_sk;
```

#### Dynamic partitioning
```sql
INSERT OVERWRITE TABLE c2 PARTITION (c_birth_month)
  SELECT c_customer_sk,c_birth_month FROM tpcds.customer;

SELECT COUNT(*) FROM c2 WHERE c_birth_month=8;
```

# Bucketing

Divide data into a fixed number of buckets.

```sql
CREATE TABLE tb10(id INT) CLUSTERED BY (id) INTO 10 BUCKETS;  

INSERT INTO tb10 VALUES (1), (5);
INSERT INTO tb10 VALUES (15), (6);
INSERT INTO tb10 VALUES (15);
INSERT INTO tb10 VALUES (10);

SELECT * FROM tb10;
```

This can be combined with partitioning as well.

```sql
CREATE TABLE parbuck (b INT, c STRING)
PARTITIONED BY (a INT)
CLUSTERED BY (b) INTO 5 BUCKETS;

INSERT INTO parbuck PARTITION (a = 1) VALUES (11, "eleven"), (12, 'twelve');
INSERT INTO parbuck PARTITION (a = 2) VALUES (23, "twenty-three"), (24, 'twenty-four');

SELECT * FROM parbuck;
```

# ORC

Up until now, we've only seen delimited file formats, but Hive supports
other formats as well. Hive probably works best with ORC files (Optimized
Row-Columnar File)

```sql
CREATE TABLE t1 (a INT, b STRING) STORED AS ORC;
INSERT INTO t1 VALUES (1, "a");

SELECT * FROM t1;

INSERT INTO t1 VALUES (2, "b");
```

Now let's try something new, updating a row.

```sql
UPDATE t1 SET b = "B" WHERE a = 2;
```

There are other supported file formats (RCFile, Avro, Parquet, Sequencefile,
etc.). The reason we've chosen ORC for further inspection is because that's
currently the only format that supports ACID tables.

# ACID

To be able to update/delete, you'll have to enable ACID and use ACID tables.
Before ACID support, Hive could only update whole partitions.

ACID table = ORC + bucketed + "transactional"="true"

```sql
CREATE TABLE t1_acid (a INT, b STRING)
CLUSTERED BY (a) INTO 2 BUCKETS STORED AS ORC
TBLPROPERTIES ("transactional"="true");

INSERT INTO t1_acid VALUES (1, "a"), (2, "b");
SELECT * FROM t1_acid;

UPDATE t1_acid SET b = "B" WHERE a = 2;
SELECT * FROM t1_acid;

DELETE FROM t1_acid WHERE a = 2;
SELECT * FROM t1_acid;
```

Let's take a look at HDFS again!

# Police

Let's try to work with something closer to reality. `police.orc_police` stores
data from the SF Police Department. From https://data.sfgov.org/Public-Safety/Police-Department-Incidents/tmnf-yvry

```sql
DESCRIBE FORMATTED police.orc_police;
SELECT COUNT(*) FROM police.orc_police;
SELECT * FROM police.orc_police LIMIT 10;

CREATE TABLE police_time STORED AS ORC AS SELECT * FROM police.orc_police ORDER BY time;
SELECT COUNT(*) FROM police_time WHERE incidntnum = 100437505;

CREATE TABLE police_ordered STORED AS ORC AS SELECT * FROM police.orc_police ORDER BY incidntnum;
SELECT COUNT(*) FROM police_ordered WHERE incidntnum = 100437505;

CREATE TABLE police_sorted STORED AS ORC AS SELECT * FROM police.orc_police SORT BY incidntnum;
SELECT COUNT(*) FROM police_sorted WHERE incidntnum = 100437505;
```

Try to find out:
 - What was the most common resolution?
 - Where were the most robberies (category = ROBBERY)?
 - Do criminals take a break on the weekends?

```sql
SELECT incidntnum, COUNT(*) c FROM police.orc_police GROUP BY incidntnum ORDER BY c DESC;

SELECT * FROM police.orc_police WHERE incidntnum = 140135145;
-- What a lovely Saturday night!
```

# Execution engines

MR vs Tez vs Tez+LLAP

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/mr_tez_llap.png]]

```sql
SET hive.execution.engine=mr;
SET hive.execution.engine=tez;

SELECT COUNT(*), c_birth_month FROM customer GROUP BY c_birth_month;
SELECT COUNT(*) FROM customer WHERE c_birth_month = 6;
```

## Tez View

Let's take a look at a visual representation of the queries we've run recently!
Start here https://veszprem17.azurehdinsight.net and click on the Tez view in the
top right menu.

Let's check the DAG for a Tez query and look at it's Graphical view. Also check
the WASB_BYTES_READ metric on the DAG Counters tab.

Look for these tables:
 - police_time
 - police_ordered
 - police_sorted

# Explain, optimization

## Getting started with explains

```sql
USE play;

EXPLAIN SELECT * FROM authors;
```

lets add a filter... and view a few more
```sql
EXPLAIN SELECT * FROM books WHERE id = 10;
EXPLAIN SELECT title FROM books WHERE id = 10;
```

## Explaining a group by

Hive uses "shuffles" to do group by's and count()-s; shuffle should be considered as a heavy operation

```sql
EXPLAIN SELECT author_id FROM books GROUP BY author_id;
EXPLAIN SELECT COUNT(*), author_id FROM books GROUP BY author_id;
```
The new explain hides how this is being done...but the old give more detail about it.

## Execution informations

Explain is fast&cheap because it doesn't do any calculation - executing the
query can give better insights.

### Explain analyze

Decorates the plan with the actual row numbers.

```sql
EXPLAIN
 SELECT a.name, COUNT(*) c FROM authors a
 GROUP BY a.name;

EXPLAIN ANALYZE 
 SELECT a.name, COUNT(*) c FROM authors a
 GROUP BY a.name;
```

## Cost based optimizer

CBO is still in development - so there might be corner cases when it bails out...

```sql
EXPLAIN
 SELECT a.name, COUNT(*) c FROM books b, authors a
 WHERE b.author_id = a.id GROUP BY b.author_id, a.name HAVING c >=3 ;
```

For this case there's a very simple workaround:

```sql
EXPLAIN
 SELECT a.name, COUNT(*) c FROM books b, authors a
 WHERE b.author_id = a.id GROUP BY b.author_id, a.name HAVING COUNT(*) >=3 ;
```

### Logical optimization

The CBO may consider propagating conditions by logic.
```sql
SET hive.cbo.enable=false;

EXPLAIN ANALYZE
SELECT c_customer_sk,ca_address_sk,c_current_addr_sk FROM customer c
JOIN customer_address ca ON c.c_current_addr_sk = ca.ca_address_sk
WHERE (ca.ca_country='United States' AND c_current_addr_sk = 26487)
 OR (ca.ca_country='United States' AND c_current_addr_sk = 2001);

EXPLAIN ANALYZE
SELECT c_customer_sk,ca_address_sk,c_current_addr_sk FROM customer c
JOIN customer_address ca ON c.c_current_addr_sk = ca.ca_address_sk
WHERE (ca.ca_country='United States' AND ca_address_sk = 26487 AND c_current_addr_sk = 26487)
 OR (ca.ca_country='United States' AND ca_address_sk = 2001 AND c_current_addr_sk = 2001);

SET hive.cbo.enable=true;

EXPLAIN ANALYZE
SELECT c_customer_sk,ca_address_sk,c_current_addr_sk FROM customer c
JOIN customer_address ca ON c.c_current_addr_sk = ca.ca_address_sk
WHERE (ca.ca_country='United States' AND c_current_addr_sk = 26487)
 OR (ca.ca_country='United States' AND c_current_addr_sk = 2001);

```

### Statistics

How to check and update statistics:

```sql
SET hive.stats.autogather=false;

DROP TABLE ccc;

CREATE TABLE ccc AS SELECT * FROM tpcds.customer; 

SELECT COUNT(*) FROM ccc;

ANALYZE TABLE ccc COMPUTE STATISTICS;

SELECT COUNT(*) FROM ccc;

SET hive.stats.autogather=true;

ANALYZE TABLE ccc COMPUTE STATISTICS FOR COLUMNS;
```

It holds informations about:

* number of rows
* data size
* min/max


### Join order

#### left deep

![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_1.png)

#### bushy
![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_2.png)

#### consider the following tables
![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_3.png)

A story for these tables: 
We have a large supermarket-chain like tesco, and we are intrested in cat shampoo (a rare product) sales in every years december.

![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_5.png)

![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_4.png)


![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_10.png)

![alt text](https://2xbbhjxc6wk3v21p62t8n4d4-wpengine.netdna-ssl.com/wp-content/uploads/2015/03/cbo_9.png)



## Joins

The utilized join type is choosen by the TezCompiler.

### Shuffle join (Merge Join)

* "reduce-side" join.

  * Data sorted/shuffled to reducers based on the
join keys
  * Both sides of join streamed to Reducer, Merge
join performed
* This is the default/fallback join type.

```sql
SET hive.explain.user=false;
SET hive.auto.convert.join=false;
SET hive.tez.dynamic.semijoin.reduction=false;


EXPLAIN
SELECT c_customer_sk,ca_address_sk,c_current_addr_sk FROM tpcds.customer c
JOIN tpcds.customer_address ca ON c.c_current_addr_sk = ca.ca_address_sk
WHERE (ca.ca_country='United States' AND c_current_addr_sk = 26487)
 OR (ca.ca_country='United States' AND c_current_addr_sk = 2001);
```

### Mapjoin

* small table must fit into memory
* small table broadcast to all tasks streaming the big table
* no shuffle/reducer
* outer table support only on big table

```sql
SET hive.explain.user=false;
SET hive.auto.convert.join=true;
SET hive.tez.dynamic.semijoin.reduction=true;


EXPLAIN
SELECT c_customer_sk,ca_address_sk,c_current_addr_sk FROM tpcds.customer c
JOIN tpcds.customer_address ca ON c.c_current_addr_sk = ca.ca_address_sk
WHERE (ca.ca_country='United States' AND c_current_addr_sk = 26487)
 OR (ca.ca_country='United States' AND c_current_addr_sk = 2001);
```


#### Tune a select to be a mapjoin

```sql
SET hive.auto.convert.join.noconditionaltask.size=336273448;

EXPLAIN
SELECT c_customer_sk,ca_address_sk,c_current_addr_sk FROM tpcds.customer c
JOIN tpcds.customer_address ca ON c.c_current_addr_sk = ca.ca_address_sk
WHERE (ca.ca_country='United States' AND c_current_addr_sk = 26487)
 OR (ca.ca_country='United States' AND c_current_addr_sk = 2001);
```

### Bucket Map Join

* Small table is dynamically bucketed and sent to the appropriate buckets of the large table
* Largest table must be bucketed on join key
* Small table must be able to fit in memory!
  * Small table / # Buckets <= NoConditionalTaskSize

### Dynamically partitioned HashJoin

* Reduce-side join
* Can use when tables are too large for
MapJoin, potentially faster than ShuffleJoin
* All tables dynamically bucketed/partitioned
based on the # Reducers, each bucket for each
table sent to the same reducer using unsorted
edge.
* Small table must be able to fit in memory!
  * Small Table Size / # Reducers <= NoConditionalTaskSize


```sql
SET hive.auto.convert.join.noconditionaltask.size=100000;
SET hive.optimize.bucketmapjoin = true;
SET hive.optimize.bucketmapjoin.sortedmerge = true;
SET mapred.reduce.tasks = 8;

DROP TABLE t_bucket_big;
DROP TABLE t_bucket_small;
CREATE TABLE t_bucket_big(c_customer_sk INT) ;
CREATE TABLE t_bucket_small(c_customer_sk INT);  

FROM tpcds.customer
INSERT OVERWRITE TABLE t_bucket_big SELECT c_customer_sk
INSERT OVERWRITE TABLE t_bucket_small SELECT c_customer_sk WHERE c_customer_sk%100==0
;

EXPLAIN 
SELECT * FROM t_bucket_small b JOIN t_bucket_big s ON (b.c_customer_sk=s.c_customer_sk);

```

## Vectorization

```sql
SET hive.vectorized.execution.enabled = true;
SET hive.vectorized.execution.reduce.enabled = true;

SET hive.vectorized.execution.enabled = false;
SET hive.vectorized.execution.reduce.enabled = false;

DROP TABLE tx;
CREATE TABLE tx AS
  SELECT (x+100)/(x-100)*x*(x+23) / ((x -1) /100) / (x-1234)
  FROM (SELECT c_customer_sk x FROM customer) t;
```

# Enhanced aggregation

We've already seen GROUP BY, but there's also GROUPING SETS, ROLLUP, and CUBE.

```sql
-- PLAIN VANILLA GROUP BY
SELECT 
  Category,
  Description,
  COUNT(IncidntNum) AS no_incidents
FROM police.orc_police
WHERE UPPER(category) LIKE ('%DRUG%')
GROUP BY 
  Category,
  Description
HAVING no_incidents > 3000 
ORDER BY no_incidents DESC;

-- GROUP BY WITH ROLLUP
SELECT 
  Category,
  Description,
  COUNT(IncidntNum) AS no_incidents
FROM police.orc_police
WHERE category LIKE ('%DRUG%')
GROUP BY 
  Category,
  Description
WITH ROLLUP
HAVING no_incidents > 3000 
ORDER BY no_incidents DESC;
 
-- GROUP BY WITH CUBE
SELECT 
  Category,
  Description,
  DayOfWeek,
COUNT(IncidntNum) AS no_incidents
FROM police.orc_police
WHERE UPPER(category) LIKE ('%DRUG%') and UPPER(description) LIKE '%POSSESSION%'
GROUP BY 
  Category,
  Description,
  DayOfWeek
WITH CUBE
HAVING no_incidents > 2000 
ORDER BY 
  dayofweek DESC, 
  category DESC, 
  description DESC;
 
-- GROUP BY WITH GROUPING SETS
SELECT 
  Category,
  Description,
  DayOfWeek,
COUNT(IncidntNum) AS no_incidents
FROM police.orc_police
WHERE UPPER(category) LIKE ('%DRUG%') and UPPER(description) LIKE '%POSSESSION%'
GROUP BY 
  Category,
  Description,
  DayOfWeek
GROUPING SETS ( (Category), 
        (Description), 
        (DayOfWeek), 
        (Category, Description), 
        (Description, DayOfWeek), 
        (Category, Description, DayOfWeek) )
```

# Analytical functions

```sql
-- ANALYTICAL FUNCTIONS WITH THREE PARTITIONS, NO ORDER NO WINDOW
SELECT 
  IncidntNum,
  Category,
  Description,
  DayOfWeek,
  Time,
  MAX(Time) OVER (PARTITION BY Category, Description, DayOfWeek)
FROM police.orc_police
 
-- ANALYTICAL FUNCTIONS WITH ORDER & WINDOW
SELECT 
  IncidntNum,
  Category,
  Description,
  DayOfWeek,
  Datum,
  Time,
  FIRST_VALUE(Time) OVER (PARTITION BY Datum ORDER BY Time ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) AS previous_time,
  LAST_VALUE(Time) OVER (PARTITION BY Datum ORDER BY Time ROWS BETWEEN CURRENT ROW AND 1 FOLLOWING) AS next_time
FROM police.orc_police
WHERE datum LIKE '12/2%/2016'
ORDER BY datum
```


# Lateral view, explode, split

```sql
CREATE TABLE tt1 (id INT, arr ARRAY<INT>);
INSERT INTO TABLE tt1 SELECT 20, ARRAY(5,6,7,8,9);
INSERT INTO TABLE tt1 SELECT 10, ARRAY(1,2,3);
SELECT * FROM tt1;
SELECT id, arr[0], arr[2] FROM tt1;

SELECT id, a FROM tt1 LATERAL VIEW explode(arr) aaa AS a;

CREATE TABLE tt2 (id INT, s STRING);
INSERT INTO tt2 VALUES (1, "a,b,c"), (2, "x,y,z,w");
SELECT id, split(s, ",") FROM tt2;
SELECT id, a FROM tt2 LATERAL VIEW explode(split(s, ",")) bbb AS a;
```


# Misc

## Hive configuration

there are many options which could be used to tune the plans and hive itself.
https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties

## Skews

```sql
SELECT COUNT(*) c, c_first_name
  FROM customer
  GROUP BY c_first_name
  ORDER BY c DESC
  LIMIT 20;

CREATE TABLE cskew(c_customer_sk BIGINT, c_first_name STRING)
  SKEWED BY (c_first_name)
  ON ('', 'James', 'John', 'Robert', 'Michael', 'William',
      'David', 'Richard', 'Charles', 'Joseph')
  STORED AS ORC;

INSERT INTO TABLE cskew SELECT c_customer_sk, c_first_name FROM customer;

SELECT COUNT(*) FROM cskew WHERE c_first_name='';
SELECT COUNT(*) FROM cskew WHERE c_first_name='Robert';
SELECT COUNT(*) FROM cskew WHERE c_first_name='Donald';
```

## Json, xml

```sql
SELECT get_json_object('{"a":123, "b": [1,"x", null]}', '$.b[1]');

SELECT xpath ('<a><b id="1"><c/></b><b id="2"><c/></b></a>',
  '/descendant::c/ancestor::b/@id');
```


## Sort by

There are some custom language extensions which are useful, like `SORT BY`.

```sql
DROP TABLE IF EXISTS tmp3;
DROP TABLE IF EXISTS tmp3x;
EXPLAIN CREATE TABLE tmp3 AS SELECT c_first_name, c_last_name FROM tpcds_text_2.customer ORDER BY c_first_name;
CREATE TABLE tmp3 AS SELECT c_first_name, c_last_name FROM tpcds_text_2.customer ORDER BY c_first_name;

EXPLAIN CREATE TABLE tmp3x AS SELECT c_first_name, c_last_name FROM tpcds_text_2.customer SORT BY c_first_name;
CREATE TABLE tmp3x AS SELECT c_first_name, c_last_name FROM tpcds_text_2.customer DISTRIBUTE BY c_last_name SORT BY c_first_name;
```

Take a look at the Tez View.

## Partition pruning

When the partition is not touched

## COUNT(DISTINCT)


```sql
SET hive.cbo.enable=false;

EXPLAIN
SELECT 'cbo-off', COUNT(DISTINCT c_birth_month) FROM customer;
SELECT 'cbo-off', COUNT(DISTINCT c_birth_month) FROM customer;

EXPLAIN
SELECT 'advised', COUNT(*) FROM (SELECT DISTINCT c_birth_month FROM customer) t;
SELECT 'advised', COUNT(*) FROM (SELECT DISTINCT c_birth_month FROM customer) t;

SET hive.cbo.enable=true;

EXPLAIN
SELECT 'cbo-on', COUNT(DISTINCT c_birth_month) FROM customer;
SELECT 'cbo-on', COUNT(DISTINCT c_birth_month) FROM customer;
```


# Exercise

Database `discogs` stores data about music records obtained from https://www.discogs.com/.
You'll find three tables there:
 - discogs_release_orc
 - discogs_artist_orc
 - discogs_label_orc

Schema:

```
DROP TABLE IF EXISTS discogs_release_text;
CREATE EXTERNAL TABLE discogs_release_text(artist_names ARRAY<STRING>, label_names ARRAY<STRING>,
 title STRING, genres ARRAY<STRING>, styles ARRAY<STRING>, country STRING, released STRING)
STORED AS TEXTFILE
LOCATION '/data/discogs_release_text';

DROP TABLE IF EXISTS discogs_artist_text;
CREATE EXTERNAL TABLE discogs_artist_text(name STRING, realname STRING, namevariations ARRAY<STRING>,
  aliases ARRAY<STRING>, profile STRING, members ARRAY<STRING>, groups ARRAY<STRING>,
  images ARRAY<STRING>, urls ARRAY<STRING>)
STORED AS TEXTFILE
LOCATION '/data/discogs_artist_text';

DROP TABLE IF EXISTS discogs_label_text;
CREATE EXTERNAL TABLE discogs_label_text(name STRING, parentlabel STRING,
  sublabels ARRAY<STRING>, contactinfo STRING,
  profile STRING, images ARRAY<STRING>, urls ARRAY<STRING>)
STORED AS TEXTFILE
LOCATION '/data/discogs_label_text';
```

Try to get familiar with these, check if you find your favorite bands in there.
Try to come up with potential use-cases and interesting questions to be answered
with this data set. Extra credit if you can combine this with the SF police data!

A few simple examples:

```
SELECT * FROM discogs.discogs_release_text LIMIT 10;

SELECT count(*) FROM discogs.discogs_release_text WHERE artist_names[0] = "Willie Rosario";

SELECT title, count(distinct artist_names) cnt FROM discogs.discogs_release_text
GROUP BY title ORDER BY cnt DESC LIMIT 10;

SELECT wordintitle, COUNT(distinct artist_names) cnt FROM discogs.discogs_release_text
LATERAL VIEW explode(split(title, ' ')) tmp AS wordintitle GROUP BY wordintitle
ORDER BY cnt DESC LIMIT 10;

SELECT artist_names, count(*) cnt FROM discogs.discogs_release_text 
GROUP BY artist_names ORDER BY cnt DESC LIMIT 25;

SELECT artist, count(*) cnt FROM discogs.discogs_release_text LATERAL VIEW explode(artist_names) tmptable AS artist
GROUP BY artist ORDER BY cnt DESC LIMIT 25;

SELECT country, count(*) cnt FROM discogs.discogs_release_text GROUP BY country ORDER BY cnt DESC LIMIT 25;
```
