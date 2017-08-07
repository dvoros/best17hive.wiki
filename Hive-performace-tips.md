
# General tips

* use tez
* use vectorization
* use LLAP
* use CBO

# Data storage

* ORC format
* consider no compression
* consider partitioning/bucketing
* If dataset is skewed consider using skews
* pattern: data might arrive in a raw format but we should transform later to the optimized storage format (let's say with a nightly scheduled job)
* store data in sorted format (in ORC) might help

# Write good sql

* use explain, explain analyze

Consider the following tips:
* use mapjoin when it is possible
* consider analytical function
* right UDFs
* denormalization
* lateral views

# Misc

* check that you really have statistics on the table (if not: `analyze ... compute statistics`, `analyze ... compute statistics for columns`)