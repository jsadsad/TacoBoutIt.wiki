# Postgres Database Schema

### `users`

column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
first_name | string | not null
last_name | string | not null
email | string | not null, indexed, unique
age | integer
location | string 
session_token | string | not null, indexed, unique
password_digest | string | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* have many reviews

### `reviews`

column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
author_id | integer | not null, indexed, foreign key
business_id | integer | not null, indexed, foreign key
content | text | not null
rating | integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* index on author_id, business_id
* author_id references users
* business_id references businesses
* reviews belongs_to users AND businesses

### `businesses`

column name | data type | details
------------ | ------------- | -------------
id | integer | not null, primary key
owner_id | integer | not null, indexed, foreign key
name | string | not null, indexed
category | string | not null
address | string | not null
city | string | not null
state | string | not null
zip_code | integer | not null
phone_number | integer | not null
website | string
created_at | datetime | not null
updated_at | datetime | not null

* owner_id references user
* index on business name
* has_many categories


