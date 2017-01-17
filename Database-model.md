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

     CREATE TABLE products (
	   page_id text,
	   product_id text,
	   amount int,
           image_id text,
	   price double,
	   description text,
	   PRIMARY KEY(page_id, product_id) 
     )