# **Spot**

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| name             | string    | not null, unique      |
| description      | text      | not null              |
| max_guests       | integer   | not null              |
| owner_id         | integer   | not null, foreign key |
| property_type_id | integer   | not null, foreign key |
| address          | string    | not null              |
| country          | string    | not null              |
| state            | string    | not null              |
| city             | string    | not null              |
| bedrooms         | integer   | not null              |
| bathrooms        | integer   | not null              |
| avail_start_date | string    | not null              |
| avail_end_date   | string    | not null              |
| booking_id       | integer   | not null, foreign key |

# **Property Images** 

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| property_id   | integer   | not null, foreign key |
| added_by_user | string    | not null              |
| image         | img       | not null              |
| created       | integer   | not null, foreign key |

# **Property Type** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| icon_image  | image     | not null              |
| created     | string    | not null              |
| modified    | string    |                       |

# **Property Reviews**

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

# **Property Amenities** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| property_id | integer   | not null, foreign key |
| amenity_id  | integer   | not null, foreign key |
| created     | dateTime  | not null              |
| modified    | dateTime  |                       |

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

# **Spot Reviews ** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| spot_id     	| integer   	| not null, foreign key 	|
| review_id   	| integer   	| not null, foreign key 	|
|             	|           	|                       	|


# **Spot Bookings ** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| spot_id     	| integer   	| not null, foreign key 	|
| booking_id   	| integer   	| not null, foreign key 	|
|             	|           	|                       	|
