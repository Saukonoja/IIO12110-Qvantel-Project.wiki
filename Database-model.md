### Database
For this project we used Apache Cassandra 3.6 with php

### Usefull links
[Apache Cassandra](http://cassandra.apache.org/download/)

[Datastax-PHP-Driver](https://github.com/datastax/php-driver)

### Tables

### Creation queries

     CREATE TABLE popularity (
	    address text,
	    counter counter,
	    PRIMARY KEY (address)
     )