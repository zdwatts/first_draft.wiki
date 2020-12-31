## Database Schema

PostgreSQL schema utilizing SQLAlchemy ORM.

### Users
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
username | string(40) | not null, unique
email | string | not null, unique
hashed_password | string | not null


### Stories
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
title | string | not null
body | string | not null
author_id | integer| not null, fk users.id

- ```author_id``` references ```Users``` table

### Comments
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
user_id | integer | not null, fk users.id
story_id | integer | not null, fk stories.id
comment | text | not null

- ```user_id``` references ```Users``` table
- ```story_id``` references ```Stories``` table

### Likes
column name | data type | details
------------|-----------|--------
id | integer | not null, pk
user_id | integer | not null, fk users.id
story_id | integer | not null, fk stories.id
count | integer | not null

- ```user_id``` references ```Users``` table
- ```story_id``` references ```Stories``` table
