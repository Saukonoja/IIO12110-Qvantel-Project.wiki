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
	    image_id int,
	    price double,
	    description text,
	    PRIMARY KEY(page_id, product_id) 
     )

     CREATE TABLE users (
	    uuid text PRIMARY KEY,
	    language text,
	    ip_address text,
	    time_zone text,
	    country text,
	    region text,
	    city text,
	    user_agent text,
	    high_priority boolean
     )

     CREATE TABLE registered_users(
	    username text PRIMARY KEY,
	    firstname text,
	    lastname text,
	    email text,
	    language text,
	    ip_address text,
	    time_zone text,
	    country text,
	    region text,
	    city text,
	    user_agent text,
	    high_priority boolean
      )

      CREATE TABLE movements(
	    uuid uuid,
	    source_page_id text,
	    dest_page_id text,
	    count counter,	
	    PRIMARY KEY(uuid, source_page_id, dest_page_id)
      )

      CREATE TABLE visits(
	    uuid uuid,
	    page_id text,
	    count counter,
	    PRIMARY KEY(uuid, page_id)
      )