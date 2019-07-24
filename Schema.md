# **Spot**

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| name             | string    | not null, unique      |
| description      | text      | not null              |
| max_guests       | integer   | not null              |
| room_type        | string    | not null
| spot_type_id     | integer   | not null, foreign key |
| address          | string    | not null              |
| country          | string    | not null              |
| state            | string    | not null              |
| city             | string    | not null              |
| neighborhood     | string    | not null              |
| bedrooms         | integer   | not null              |
| bathrooms        | integer   | not null              |
| avail_start_date | string    | not null              |
| avail_end_date   | string    | not null              |
| booking_id       | integer   | not null, foreign key |
| rating_id        | integer   | not null, foreign key |
| total_cost       | integer   | not null          

# **Property Images** 

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| property_id   | integer   | not null, foreign key |
| image         | image     | not null              |
| created       | integer   | not null, foreign key |

# **Spot Type** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| icon_image  | image     | not null              |
| created     | string    | not null              |
| modified    | string    |                       |

# **Spot Reviews**

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| property_id    | integer   | not null, foreign key |
| review_by_user | string    | not null              |
| comment        | text      | not null              |
| rating         | integer   | not null              |
| created        | dateTime  | not null              |
| modified       | dateTime  |                       |
|                |           |                       |

# **Spot Amenities** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| property_id | integer   | not null, foreign key |
| amenity_id  | integer   | not null, foreign key |


# **Amenities** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| icon_image  | image     | not null              |
| created     | dateTime  | not null              |
| modified    | dateTime  |                       |

# **Users** 

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | dateTime  | not null                  |
| updated_at      | dateTime  | not null                  |

# **Spot Reviews** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| spot_id     	| integer   	| not null, foreign key 	|
| review_id   	| integer   	| not null, foreign key 	|
|             	|           	|                       	|


# **Reviews** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| comment     	| integer   	| not null, foreign key 	|
| user_id   	| integer   	| not null, foreign key 	|



# **Spot Bookings** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| spot_id     	| integer   	| not null, foreign key 	|
| booking_id   	| integer   	| not null, foreign key 	|
|             	|           	|                       	|


# **Bookings** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| start_date    | integer   	| not null, foreign key 	|
| end_date   	| integer   	| not null, foreign key 	|
| guests        | integer       | not null               	|

# **Ratings** 

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| rating        | integer   	| not null	                |