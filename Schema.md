# **spots**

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
| rating           | integer   | not null              |
| spot_type        | string    | not null              |
| icon_image       | image     | not null              |

# **spot_Images**  

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| property_id   | integer   | not null, foreign key |
| image         | image     | not null              |

# **spot_Types** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| icon_image  | image     | not null              |
| created     | string    | not null              |
| modified    | string    |                       |

# **reviews**

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| property_id    | integer   | not null, foreign key |
| reviewer_id    | integer   | not null, foreign key |
| comment        | text      | not null              |
| rating         | integer   | not null              |
| created        | dateTime  | not null              |
| modified       | dateTime  |                       |
|                |           |                       |


# **spot_Amenities** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| property_id | integer   | not null, foreign key |
| amenity_id  | integer   | not null, foreign key |


# **amenities** 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| icon_image  | image     | not null              |
| created     | dateTime  | not null              |
| modified    | dateTime  |                       |

# **users** 

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| email           | string    | not null,indexed,unique   |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | dateTime  | not null                  |
| updated_at      | dateTime  | not null                  |


# **bookings** 
| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| start_date    | date  	| not null 	                |
| end_date   	| date   	| not null 	                |
| guests        | integer       | not null               	|
| spot_id       | integer       | not null, foreign key         |
| booker_id     | integer       | not null, foreign key

