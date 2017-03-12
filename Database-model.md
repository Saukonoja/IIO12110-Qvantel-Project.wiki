### Database
For this project we used Apache Cassandra 3.6 with php

### Usefull links
[Apache Cassandra](http://cassandra.apache.org/download/)

[Datastax-PHP-Driver](https://github.com/datastax/php-driver)

### Tables

### Creation queries

     CREATE TABLE drupal.products (
           category_id text,
           product_id text,
           age_segment int,
           amount int,
           climate_segment text,
           country_segment text,
           description_fi text,
           description_ru text,
           high_priority_segment boolean,
           image_link text,
           os_segment text,
           price double,
           times_purchased int,
           times_viewed int,
           wealth_segment text,
           PRIMARY KEY (category_id, product_id)
     ) WITH CLUSTERING ORDER BY (product_id ASC)

     
     CREATE TABLE drupal.segment_users (
           uuid uuid PRIMARY KEY,
           age_segment int,
           city text,
           climate_segment text,
           country text,
           high_priority_segment boolean,
           ip_address text,
           language text,
           os_segment text,
           region text,
           time_zone text,
           wealth_segment text
     )

      CREATE TABLE drupal.registered_segment_users (
           username text PRIMARY KEY,
           age_segment int,
           city text,
           climate_segment text,
           country text,
           email text,
           firstname text,
           high_priority_segment boolean,
           ip_address text,
           language text,
           lastname text,
           os_segment text,
           password text,
           region text,
           time_zone text,
           wealth_segment text
      ) 

      CREATE TABLE drupal.visits(
	    uuid uuid,
	    page_id text,
	    count counter,
	    PRIMARY KEY(uuid, page_id)
      ) WITH CLUSTERING ORDER BY (page_id ASC)

      CREATE TABLE drupal.ads (
            ad_id text,
            high_priority_segment boolean,
            image_link text,
            PRIMARY KEY (ad_id, high_priority_segment)
      ) WITH CLUSTERING ORDER BY (high_priority_segment ASC)
 
      CREATE TABLE drupal.popularity (
            address text PRIMARY KEY,
            counter counter
      )

      CREATE TABLE drupal.rule_settings (
            rule_name text PRIMARY KEY,
            enabled boolean
      )  
 
      CREATE TABLE drupal.users_cart (
            uuid uuid,
            product_id text,
            amount int,
            image_link text,
            price double,
            PRIMARY KEY (uuid, product_id)
      ) WITH CLUSTERING ORDER BY (product_id ASC)

      CREATE TABLE drupal.registered_users_cart (
            username text,
            product_id text,
            amount int,
            image_link text,
            price double,
            PRIMARY KEY (username, product_id)
      ) WITH CLUSTERING ORDER BY (product_id ASC)

      CREATE TABLE drupal.users_purchases (
            uuid uuid,
            timeuuid timeuuid,
            product_id text,
            amount int,
            image_link text,
            price double,
            PRIMARY KEY (uuid, timeuuid, product_id)
      ) WITH CLUSTERING ORDER BY (timeuuid ASC, product_id ASC)

      CREATE TABLE drupal.registered_users_purchases (
            username text,
            timeuuid timeuuid,
            product_id text,
            amount int,
            image_link text,
            price double,
            PRIMARY KEY (username, timeuuid, product_id)
      ) WITH CLUSTERING ORDER BY (timeuuid ASC, product_id ASC)

