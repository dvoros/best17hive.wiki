# Loading Discogs data into Hive

Discogs data is available in XML format at https://data.discogs.com.

Hive is able to read XML files through custom SerDes, but we'd like to convert
the data to a more Hive-friendly format (e.g. ORC).

We're gonna load the XMLs into Hive and read them once with an XML SerDe while
writing them into a new table with ORC format.

## Download data

Download the latest artists.xml.gz, labels.xml.gz, masters.xml.gz and
releases.xml.gz files.

Example:

```
wget https://discogs-data.s3-us-west-2.amazonaws.com/data/2017/discogs_20170801_artists.xml.gz
wget https://discogs-data.s3-us-west-2.amazonaws.com/data/2017/discogs_20170801_labels.xml.gz
wget https://discogs-data.s3-us-west-2.amazonaws.com/data/2017/discogs_20170801_masters.xml.gz
wget https://discogs-data.s3-us-west-2.amazonaws.com/data/2017/discogs_20170801_releases.xml.gz
```

## Extract and cleanse

We must preprocess the data a bit before reading with Hive:
 - There are some control characters that we need to get rid of since they would
break XML processing.
 - Nested `<label>` nodes would break our SerDe, so we'll have to rename them

```
# Control characters
gunzip -c discogs_20170801_artists.xml.gz | tr -d '\000-\011\013\014\016-\037' > artists-clean.xml
gunzip -c discogs_20170801_labels.xml.gz | tr -d '\000-\011\013\014\016-\037' > labels-clean.xml
gunzip -c discogs_20170801_masters.xml.gz | tr -d '\000-\011\013\014\016-\037' > masters-clean.xml
gunzip -c discogs_20170801_releases.xml.gz | tr -d '\000-\011\013\014\016-\037' > releases-clean.xml

# Nested labels
xmlstarlet ed --inplace -O -r '/labels/label/sublabels/label' -v 'sublabel' labels-clean.xml
```

## Put on HDFS and load into Hive tables

Put all cleansed XMLs on HDFS with:

```
hdfs dfs -put *-clean.xml /tmp
```

Download the XML SerDe:

```
wget http://search.maven.org/remotecontent?filepath=com/ibm/spss/hive/serde2/xml/hivexmlserde/1.0.5.3/hivexmlserde-1.0.5.3.jar -O /tmp/xmlserde.jar
```

Then start a beeline session and create a database and tables with the custom
SerDe:

```
ADD JAR /tmp/xmlserde.jar;

CREATE DATABASE discogs;
USE discogs;

DROP TABLE IF EXISTS discogs_artist_xml;
CREATE TABLE discogs_artist_xml(name STRING, realname STRING, namevariations ARRAY<STRING>,
  aliases ARRAY<STRING>, profile STRING, members ARRAY<STRING>, groups ARRAY<STRING>, images ARRAY<STRING>, urls ARRAY<STRING>)
ROW FORMAT SERDE 'com.ibm.spss.hive.serde2.xml.XmlSerDe'
WITH SERDEPROPERTIES (
"column.xpath.name"="/artist/name/text()",
"column.xpath.realname"="/artist/realname/text()",
"column.xpath.namevariations"="/artist/namevariations/name/text()",
"column.xpath.aliases"="/artist/aliases/name/text()",
"column.xpath.profile"="/artist/profile/text()",
"column.xpath.members"="/artist/members/name/text()",
"column.xpath.groups"="/artist/groups/name/text()",
"column.xpath.images"="/artist/images/image/@uri",
"column.xpath.urls"="/artist/urls/url/text()"
)
STORED AS
INPUTFORMAT 'com.ibm.spss.hive.serde2.xml.XmlInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
TBLPROPERTIES (
"xmlinput.start"="<artist>",
"xmlinput.end"="</artist>"
);
LOAD DATA INPATH '/tmp/artists-clean.xml' INTO TABLE discogs_artist_xml;

DROP TABLE IF EXISTS discogs_release_xml;
CREATE TABLE discogs_release_xml(artist_names ARRAY<STRING>, label_names ARRAY<STRING>,
  title STRING, genres ARRAY<STRING>, styles ARRAY<STRING>, country STRING, released STRING)
ROW FORMAT SERDE 'com.ibm.spss.hive.serde2.xml.XmlSerDe'
WITH SERDEPROPERTIES (
"column.xpath.artist_names"="/release/artists/artist/name/text()",
"column.xpath.label_names"="/release/labels/label/@name",
"column.xpath.title"="/release/title/text()",
"column.xpath.genres"="/release/genres/genre/text()",
"column.xpath.styles"="/release/styles/style/text()",
"column.xpath.country"="/release/country/text()",
"column.xpath.released"="/release/released/text()"
)
STORED AS
INPUTFORMAT 'com.ibm.spss.hive.serde2.xml.XmlInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
TBLPROPERTIES (
"xmlinput.start"="<release ",
"xmlinput.end"="</release>"
);
LOAD DATA INPATH '/tmp/releases-clean.xml' INTO TABLE discogs_release_xml;

DROP TABLE IF EXISTS discogs_label_xml;
CREATE TABLE discogs_label_xml(name STRING, parentlabel STRING,
  sublabels ARRAY<STRING>, contactinfo STRING,
  profile STRING, images ARRAY<STRING>, urls ARRAY<STRING>)
ROW FORMAT SERDE 'com.ibm.spss.hive.serde2.xml.XmlSerDe'
WITH SERDEPROPERTIES (
"column.xpath.name"="/label/name/text()",
"column.xpath.parentlabel"="/label/parentLabel/text()",
"column.xpath.sublabels"="/label/sublabels/label/text()",
"column.xpath.contactinfo"="/label/contactinfo/text()",
"column.xpath.profile"="/label/profile/text()",
"column.xpath.images"="/artist/images/image/@uri",
"column.xpath.urls"="/artist/urls/url/text()"
)
STORED AS
INPUTFORMAT 'com.ibm.spss.hive.serde2.xml.XmlInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
TBLPROPERTIES (
"xmlinput.start"="<label>",
"xmlinput.end"="</label>"
);
LOAD DATA INPATH '/tmp/labels-clean.xml' INTO TABLE discogs_label_xml;
```

## Create ORC tables

```
DROP TABLE IF EXISTS discogs_artist_orc;
CREATE TABLE discogs_artist_orc STORED AS ORC AS SELECT * FROM discogs_artist_xml SORT BY name;

DROP TABLE IF EXISTS discogs_release_orc;
CREATE TABLE discogs_release_orc STORED AS ORC AS SELECT * FROM discogs_release_xml SORT BY title;

DROP TABLE IF EXISTS discogs_label_orc;
CREATE TABLE discogs_label_orc STORED AS ORC AS SELECT * FROM discogs_label_xml SORT BY name;
```

## Get ORC files

We'll download the files from HDFS to be able to save them for later:

```
hdfs dfs -get /apps/hive/warehouse/discogs.db/discogs_artist_orc
hdfs dfs -get /apps/hive/warehouse/discogs.db/discogs_release_orc
hdfs dfs -get /apps/hive/warehouse/discogs.db/discogs_label_orc
```
