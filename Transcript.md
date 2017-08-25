# Basic SQL

Hive speaks an sql dialect which feels to be very similar to mysql at first...

## Creating your own database

```sql
-- Let's see what we've got here!
show databases;

-- Create a database where you'll store your tables. We'll refer to this as `myname`.
create database myname;

-- Be careful not to disturb others. It's quite simple to drop a database:
drop database yourname cascade;

-- Recreate what we've just dropped
create database myname;


-- From now on, we'll be using our own `myname` database.
use myname;

-- It should be empty. (unless your name is *default*) 
show tables;
```

# Some basic SQL

Let's create two tables.
```sql
create table books(id int, title string, author_id int);
create table authors(id int, name string);

-- Now make up some authors and books.

insert into authors values
  (1, 'J. K. Rouling'),
  (2, 'J. R. R. Jr. R. C. S. Tolkien'),
  (3, 'Steven Hawkings'),
  (4, 'Virginia Woolf');

insert into books values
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

select * from authors;
select count(*) from authors;
select * from books;
select count(*) from books;

select * from books where id = 10;
select * from books where author_id = 2;
select count(*), author_id from books group by author_id;

-- You can use subqueries,

select count(*) from
  (select count(*) c, author_id from books group by author_id) t;
```

Joining
```sql
select a.name, b.title from books b join authors a on b.author_id = a.id;
```

Other join types
```sql
select a.name, b.title from books b left outer join authors a on b.author_id = a.id;
select a.name, b.title from books b right outer join authors a on b.author_id = a.id;
select a.name, b.title from books b full outer join authors a on b.author_id = a.id;
select a.name, b.title from books b inner join authors a on b.author_id = a.id;

select a.name, b.title from books b, authors a where b.author_id = a.id;
```

Do some grouping:
```sql
select a.name, count(*) c
  from books b, authors a
  where b.author_id = a.id
  group by b.author_id, a.name;

select a.name, count(*) c
  from books b, authors a
  where b.author_id = a.id
  group by b.author_id, a.name order by c;

select a.name, b.title
  from books b, authors a
  where b.author_id = a.id and a.name='J. K. Rouling';

select a.name, count(*) c
  from books b, authors a
  where b.author_id = a.id
  group by b.author_id, a.name having c >=3 ;
```

https://cwiki.apache.org/confluence/display/Hive/LanguageManual+DDL

# Storage on HDFS

Let's return to creating databases and tables. How are tables stored?

```sql

create table t1(id int);

insert into t1 values (11), (22), (33);
insert into t1 values (44), (55);
insert into t1 values (66), (77);
```

Let's take a look at HDFS:

```bash
hdfs dfs -ls /hive/warehouse/...
hdfs dfs -cat ...
```

With more data types and custom delimiters:

```sql
create table t2 (id int, name string, salary double);
insert into t2 values (1, 'aaa', 2.3), (2, 'bbb', 1000000000);

create table t3 (id int, name string, salary double)
row format delimited fields terminated by '|';
insert into t3 values (1, 'aaa', 2.3), (2, 'bbb', 1000000000);
```

Be careful though!

```sql
insert into t3 values (1, 'vvv|bbb', 2.3), (2, 'bbb', 1000000000);
```

# Metadata

Let's take a look at what do we know about a table:

```sql
show databases;

show tables;

describe tpcds.customer;

describe extended tpcds.customer;

describe formatted tpcds.customer;

show create table t1;
```

# Partitioning

With partitions you can split your tables into partitions based on some columns.
To improve performance and make tables easier to manage, Hive tables are almost
always partitioned.

#### Creating a partitioned table

```sql
select count(*) from tpcds.customer where c_birth_month=2;

create table c2(c_customer_sk bigint) partitioned by (c_birth_month int);

select * from c2;

describe c2;
```

#### Insert data into a partitioned table

```sql
insert into table c2 partition (c_birth_month=1) values (111), (222), (333);
insert into table c2 partition (c_birth_month=2) values (1), (2);
insert into table c2 partition (c_birth_month=3) values (444), (555);

select * from c2;
```

#### Populating a partitioned table

Load data to this table from the TPCDS table:

```sql
insert overwrite table c2 partition (c_birth_month=1)
  select c_customer_sk from tpcds.customer where c_birth_month=1;

insert into table c2 partition (c_birth_month=2)
  select c_customer_sk from tpcds.customer where c_birth_month=2;

insert into table c2 partition (c_birth_month=3)
  select c_customer_sk from tpcds.customer where c_birth_month=3;
```

The values 1,111,444 are not in tpcds.customer...
```sql
select count(*) from tpcds.customer where c_customer_sk in (1,111,444);
```

Will this query return anything?
```sql
select * from c2 where c_customer_sk in (1,111,444);
```

#### Removing data from a partitioned table
```sql
truncate table c2;
show partitions c2;
alter table c2 drop partition (c_birth_month=1);
show partitions c2;
alter table c2 drop partition (c_birth_month!=1);
show partitions c2;
```

#### Multiple inserts (Hive extension)

```sql
from tpcds.customer
insert overwrite table c2 partition (c_birth_month=1) select c_customer_sk
insert overwrite table c2 partition (c_birth_month=2) select c_customer_sk
insert overwrite table c2 partition (c_birth_month=3) select c_customer_sk
;
```

#### Dynamic partitioning
```sql
insert overwrite table c2 partition (c_birth_month)
  select c_customer_sk,c_birth_month from tpcds.customer;

select count(*) from c2 where c_birth_month=8;
```

# Bucketing

Divide data into a fixed number of buckets.

```sql
create table tb10(id int) clustered by (id) into 10 buckets;  

insert into tb10 values (1), (5);
insert into tb10 values (15), (6);
insert into tb10 values (15);
insert into tb10 values (10);

select * from tb10;
```

This can be combined with partitioning as well.

```sql
create table parbuck (b int, c string)
partitioned by (a int)
clustered by (b) into 5 buckets;

insert into parbuck partition (a = 1) values (11, "eleven"), (12, 'twelve');
insert into parbuck partition (a = 2) values (23, "twenty-three"), (24, 'twenty-four');

select * from parbuck;
```

# ORC

Up until now, we've only seen delimited file formats, but Hive supports
other formats as well. Hive probably works best with ORC files (Optimized
Row-Columnar File)

```
create table t1 (a int, b string) stored as orc;
insert into t1 values (1, "a");

select * from t1;

insert into t1 values (2, "b");
```

Now let's try something new, updating a row.

```
update t1 set b = "B" where a = 2;
```

There are other supported file formats (RCFile, Avro, Parquet, Sequencefile,
etc.). The reason we've chosen ORC for further inspection is because that's
currently the only format that supports ACID tables.

# ACID

To be able to update/delete, you'll have to enable ACID and use ACID tables.
Before ACID support, Hive could only update whole partitions.

ACID table = ORC + bucketed + "transactional"="true"

```
CREATE TABLE t1_acid (a int, b string)
CLUSTERED BY (a) INTO 2 BUCKETS STORED AS ORC
TBLPROPERTIES ("transactional"="true");

insert into t1_acid values (1, "a"), (2, "b");
select * from t1_acid;

update t1_acid set b = "B" where a = 2;
select * from t1_acid;

delete from t1_acid where a = 2;
select * from t1_acid;
```

Let's take a look at HDFS again!

# Police

Let's try to work with something closer to reality. `police.orc_police` stores
data from the SF Police Department. From https://data.sfgov.org/Public-Safety/Police-Department-Incidents/tmnf-yvry

```
describe formatted police.orc_police;
select count(*) from police.orc_police;
select * from police.orc_police limit 10;

create table police_time stored as orc as select * from police.orc_police order by time;
select count(*) from police_time where incidntnum = 100437505;

create table police_ordered stored as orc as select * from police.orc_police order by incidntnum;
select count(*) from police_ordered where incidntnum = 100437505;

create table police_sorted stored as orc as select * from police.orc_police sort by incidntnum;
select count(*) from police_sorted where incidntnum = 100437505;
```

Try to find out:
 - What was the most common resolution?
 - Where were the most robberies (category = ROBBERY)?
 - Do criminals take a break on the weekends?

```
select incidntnum, count(*) c from police.orc_police group by incidntnum order by c desc;

select * from police.orc_police where incidntnum = 140135145;
-- What a lovely Saturday night!
```

# Execution engines

MR vs Tez vs Tez+LLAP

[[https://github.com/dvoros/best17hive/raw/master/wiki-images/mr_tez_llap.png]]

```sql
set hive.execution.engine=mr;
set hive.execution.engine=tez;

select count(*), c_birth_month from customer group by c_birth_month;
select count(*) from customer where c_birth_month = 6;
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
use play;

explain select * from authors;
```

lets add a filter... and view a few more
```sql
explain select * from books where id = 10;
explain select title from books where id = 10;
```

## Explaining a group by

Hive uses "shuffles" to do group by's and count()-s; shuffle should be considered as a heavy operation

```sql
explain select author_id from books group by author_id;
explain select count(*), author_id from books group by author_id;
```
The new explain hides how this is being done...but the old give more detail about it.

## Execution informations

Explain is fast&cheap beacuse it doesn't do any calculation - executing the query can give better insights.

### Explain analyze

Decorates the plan with the actual row numbers.

```sql
explain
 select a.name, count(*) c from authors a
 group by a.name;

explain analyze 
 select a.name, count(*) c from authors a
 group by a.name;
```

## Cost based optimizer

CBO is still in development - so there might be corner cases when it bails out...

```sql
explain
 select a.name, count(*) c from books b, authors a
 where b.author_id = a.id group by b.author_id, a.name having c >=3 ;
```

For this case there's a very simple workaround:

```sql
explain
 select a.name, count(*) c from books b, authors a
 where b.author_id = a.id group by b.author_id, a.name having count(*) >=3 ;
```

### Logical optimization

The CBO may consider propagating conditions by logic.
```sql
set hive.cbo.enable=false;

explain analyze
select c_customer_sk,ca_address_sk,c_current_addr_sk from customer c
join customer_address ca on c.c_current_addr_sk = ca.ca_address_sk
where (ca.ca_country='United States' and c_current_addr_sk = 26487)
 or (ca.ca_country='United States' and c_current_addr_sk = 2001);

explain analyze
select c_customer_sk,ca_address_sk,c_current_addr_sk from customer c
join customer_address ca on c.c_current_addr_sk = ca.ca_address_sk
where (ca.ca_country='United States' and ca_address_sk = 26487 and c_current_addr_sk = 26487)
 or (ca.ca_country='United States' and ca_address_sk = 2001 and c_current_addr_sk = 2001);

set hive.cbo.enable=true;

explain analyze
select c_customer_sk,ca_address_sk,c_current_addr_sk from customer c
join customer_address ca on c.c_current_addr_sk = ca.ca_address_sk
where (ca.ca_country='United States' and c_current_addr_sk = 26487)
 or (ca.ca_country='United States' and c_current_addr_sk = 2001);

```

### Statistics

How to check and update statistics:

```sql
set hive.stats.autogather=false;

drop table ccc;

create table ccc as select * from tpcds.customer; 

select count(*) from ccc;

analyze table ccc compute statistics;

select count(*) from ccc;

set hive.stats.autogather=true;

analyze table ccc compute statistics for columns;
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
set hive.explain.user=false;
set hive.auto.convert.join=false;
set hive.tez.dynamic.semijoin.reduction=false;


explain
select c_customer_sk,ca_address_sk,c_current_addr_sk from tpcds.customer c
join tpcds.customer_address ca on c.c_current_addr_sk = ca.ca_address_sk
where (ca.ca_country='United States' and c_current_addr_sk = 26487)
 or (ca.ca_country='United States' and c_current_addr_sk = 2001);
```

### Mapjoin

* small table must fit into memory
* small table broadcast to all tasks streaming the big table
* no shuffle/reducer
* outer table support only on big table

```sql
set hive.explain.user=false;
set hive.auto.convert.join=true;
set hive.tez.dynamic.semijoin.reduction=true;


explain
select c_customer_sk,ca_address_sk,c_current_addr_sk from tpcds.customer c
join tpcds.customer_address ca on c.c_current_addr_sk = ca.ca_address_sk
where (ca.ca_country='United States' and c_current_addr_sk = 26487)
 or (ca.ca_country='United States' and c_current_addr_sk = 2001);
```


#### Tune a select to be a mapjoin

```sql
set hive.auto.convert.join.noconditionaltask.size=336273448;

explain
select c_customer_sk,ca_address_sk,c_current_addr_sk from tpcds.customer c
join tpcds.customer_address ca on c.c_current_addr_sk = ca.ca_address_sk
where (ca.ca_country='United States' and c_current_addr_sk = 26487)
 or (ca.ca_country='United States' and c_current_addr_sk = 2001);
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
set hive.auto.convert.join.noconditionaltask.size=100000;
set hive.optimize.bucketmapjoin = true;
set hive.optimize.bucketmapjoin.sortedmerge = true;
set mapred.reduce.tasks = 8;

drop table t_bucket_big;
drop table t_bucket_small;
create table t_bucket_big(c_customer_sk int) ;
create table t_bucket_small(c_customer_sk int);  

from tpcds.customer
insert overwrite table t_bucket_big select c_customer_sk
insert overwrite table t_bucket_small select c_customer_sk where c_customer_sk%100==0
;

explain 
select * from t_bucket_small b join t_bucket_big s on (b.c_customer_sk=s.c_customer_sk);

```

## Vectorization

```sql
set hive.vectorized.execution.enabled = true;
set hive.vectorized.execution.reduce.enabled = true;

set hive.vectorized.execution.enabled = false;
set hive.vectorized.execution.reduce.enabled = false;

drop table tx;
create table tx as
  select (x+100)/(x-100)*x*(x+23) / ((x -1) /100) / (x-1234)
  from (select c_customer_sk x from customer) t;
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


# Lateral view

```sql
create table tt1 (id int, arr array<int>);
insert into table tt1 select 20, array(5,6,7,8,9);
insert into table tt1 select 10, array(1,2,3);
select * from tt1;
select id, arr[0], arr[2] from tt1;

select id, a from tt1 lateral view explode (arr) aaa as a;

create table tt2 (id int, s string);
insert into tt2 values (1, "a,b,c"), (2, "x,y,z,w");
select id, split(s,",") from tt2;
select id, a from tt2 lateral view explode (split(s,",")) bbb as a;
```


# Misc

## Hive configuration

there are many options which could be used to tune the plans and hive itself.
https://cwiki.apache.org/confluence/display/Hive/Configuration+Properties

## Skews

```sql
select count(*) c, c_first_name
  from customer
  group by c_first_name
  order by c desc
  limit 20;

create table cskew(c_customer_sk bigint, c_first_name string)
  skewed by (c_first_name)
  on ('', 'James', 'John', 'Robert', 'Michael', 'William',
      'David', 'Richard', 'Charles', 'Joseph')
  stored as orc;

insert into table cskew select c_customer_sk, c_first_name from customer;

select count(*) from cskew where c_first_name='';
select count(*) from cskew where c_first_name='Robert';
select count(*) from cskew where c_first_name='Donald';
```

## Json, xml

```sql
select get_json_object('{"a":123, "b": [1,"x", null]}', '$.b[1]');

select xpath ('<a><b id="1"><c/></b><b id="2"><c/></b></a>',
  '/descendant::c/ancestor::b/@id');
```


## Sort by

There are some custom language extensions which are usefull...like `SORT BY`.

```sql
drop table if exists tmp3;
drop table if exists tmp3x;
explain create table tmp3 as select c_first_name, c_last_name from tpcds_text_2.customer order by c_first_name;
create table tmp3 as select c_first_name, c_last_name from tpcds_text_2.customer order by c_first_name;

explain create table tmp3x as select c_first_name, c_last_name from tpcds_text_2.customer sort by c_first_name;
create table tmp3x as select c_first_name, c_last_name from tpcds_text_2.customer distribute by c_last_name sort by c_first_name;
```

Take a look at the Tez View.


## Partition pruning

When the partition is not touched


## count(distinct)


```sql
set hive.cbo.enable=false;

explain
select 'cbo-off',count(distinct c_birth_month) from customer;
select 'cbo-off',count(distinct c_birth_month) from customer;

explain
select 'advised',count(*) from (select distinct c_birth_month from customer) t;
select 'advised',count(*) from (select distinct c_birth_month from customer) t;

set hive.cbo.enable=true;

explain
select 'cbo-on',count(distinct c_birth_month) from customer;
select 'cbo-on',count(distinct c_birth_month) from customer;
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
