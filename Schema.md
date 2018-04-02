# User

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **firstname**       | string        | not null                                                 |
| **lastname**        | string        | not null                                                 |
| **username**        | string        | not null, indexed, unique                                |
| **password_digest** | string        | not null                                                 |
| **session_token**   | string        | not null, indexed, unique                                |
| **country_code**    | string        | optional                                                 |
| **phone_number**    | string        | optional                                                 |
| **reservation_id**  | integer       | not null, foreign key (references reservations), indexed |
| **favorite_id**     | integer       | not null, foreign key (references restaurants), indexed  |

# Restaurant

| Column Name                  | Data Type     | Details                                                  |
| -----------------------------|---------------| ---------------------------------------------------------|
| **id**                           | integer       | not null, primary key                                    |
| **name**                         | string        | not null                                                 |                                             
| **phone_number**                 | string        | optional                                                 |
| **website**                      | string        | optional                                                 |
| **hours**                        | string        | optional                                                 |
| **dining_style**                 | string        | optional                                                 |
| **payment_option_id**            | integer       | optional                                                 |
| **dress_code**                   | integer       | optional                                                 |
| **executive_chef**               | integer       | optional                                                 |
| **description**                  | integer       | not null                                                 |
| **private_party_facilities**     | string        | optional                                                 |
| **private_party_contact**        | integer       | optional                                                 |
| **menu_link**                    | integer       | optional                                                 |
| **price_range**                  | integer       | optional                                                 |
| **location_id**                  | integer       | not null, foreign key (references location), indexed     |  
| **tag_id**                       | integer       | not null, foreign key (references tag), indexed          |                                   
| **photo_id**                     | integer       | not null, foreign key (references photo), indexed        |
| **menu_id**                      | integer       | not null, foreign key (references menu), indexed         |
| **review_id**                    | integer       | not null, foreign key (references review), indexed       |
| **reservation_id**               | integer       | not null, foreign key (references reservation), indexed  |
| **cuisine_id**                   | integer       | not null, foreign key (references cuisine), indexed      |

# Review

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **username**        | string        | not null (this will not be a reference to the user)      |                                    
| **body**            | string        | not null                                                 |
| **rating**          | string        | not null                                                 |
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   |    

# Reservation

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**             | integer       | not null, primary key                                    |
| **party_size**      | string        | not null                                                 |                                    
| **date**            | string        | not null                                                 |
| **points**          | integer       | not null                                                 |
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   |    
| **user_id**         | integer       | not null, foreign key (references user), indexed         |  

# Location

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **latitude**        | double        | not null                                                 |
| **longitude**       | double        | not null                                                 |
| **address**         | string        | optional                                                 |
| **neighborhood**    | string        | optional                                                 |
| **cross_street**    | integer       | optional                                                 | 
| **parking_details** | string        | optional                                                 |
| **url**             | string        | optional                                                 | 
| **reservation_id**  | integer       | not null, foreign key (references reservation), indexed  |
| **menu_id**         | string        | optional                                                 |   

# Menu

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **name**            | string        | not null                                                 |
| **last_update**     | date          | not null                                                 |
| **menu_section_id** | integer       | not null, foreign key (references menu_section), indexed |
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   |    

# MenuSection

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **title**           | string        | optional: true                                           |
| **description**     | string        | optional: true                                           |
| **dish_id**         | integer       | not null, foreign key (references dish), indexed         |
| **menu_id**         | integer       | not null, foreign key (references menu), indexed         |   

# Dish

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **name**            | string        | not null                                                 |
| **description**     | string        | optional: true                                           |
| **price**           | string        | not null                                                 |
| **menu_id**         | integer       | not null, foreign key (references menu), indexed         |   

# Cuisine

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **name**            | string        | not null                                                 |                                    
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   |   

# Payment_Option

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **name**            | string        | not null                                                 |   
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   | 

# Tag

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **name**            | string        | not null                                                 |                                    
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   |   

# Photo

| Column Name     | Data Type     | Details                                                  |
| ----------------|---------------| ---------------------------------------------------------|
| **id**              | integer       | not null, primary key                                    |
| **url**             | string        | not null                                                 |                                    
| **restaurant_id**   | integer       | not null, foreign key (references restaurant), indexed   |                       