### Usefull links
[Apache Cassandra](http://cassandra.apache.org/download/)

[Datastax-Php-Driver](https://github.com/datastax/php-driver)

### Database
For this project we used Apache Cassandra 3.6 with Datasax-Php-Driver.

Our database solution was designed to run with three Cassandra nodes, the primary node running on its own EC2 instance, one secondary node running on the same instance as our site and the last node running on the same instance as Jenkins. This would have utilized all of the hardware we had in our disposal. For cost and practical reasons, at the beginning of our project we used only one node running on the same instance as our site. Even though we had the ability to achieve this as it was designed, due to the nature of our project being only a proof of concept, we did not see the need to use 3 nodes so we only added a 'backup' node to our 'Jenkins' instance and kept the primary node as it was from the beginning. Backup node has all the data that primary node has but our site only communicates with primary node.

### Tables
For our site we used one keyspace 'drupal' and 11 tables listed below.

'**products**' contains all the information about the products on our site.

'**segment_users**' contains all the information about **unregistered** users.

'**registered_segment_users**' contains all the information about **registered** users.

'**visits**' contains a number of visits by user.

'**ads**' contains info needed to display ads.

'**popularity**' contains data about our sites pages popularity(how many visits per page)-

'**rule_settings**' contains settings data for rule_engine.

'**users_cart**' contains carted products of **unregistered** users.

'**registered_users_cart**' contains carted products of **registered** users.

'**users_purchases**' contains all purchases made by **unregistered** users.

'**registered_users_purchases**' contains all purchases made by **registered** users.

[Tietokantakaavio](http://i.imgur.com/setQLhh.png)

![Tietokantakaavio](http://i.imgur.com/setQLhh.png)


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

