# Postgres Database Schema

### `users`

column name | data type | details
------------ | ------------- | -------------
`id` | integer | not null, primary key
`first_name` | string | not null
`last_name` | string | not null
`email` | string | not null, indexed, unique
`age` | integer
`location` | string 
`session_token` | string | not null, indexed, unique
`password_digest` | string | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `username`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

### `reviews`

column name | data type | details
------------ | ------------- | -------------
`id` | integer | not null, primary key
`author_id` | integer | not null, indexed, foreign key
`business_id` | integer | not null, indexed, foreign key
`content` | text | not null
`rating` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `author_id` 
* index on `business_id`

### `businesses`

column name | data type | details
------------ | ------------- | -------------
`id` | integer | not null, primary key
`name` | string | not null, indexed
`category` | string | not null
`address` | string | not null
`city` | string | not null
`state` | string | not null
`zip_code` | integer | not null
`phone_number` | integer | not null
`website` | string
`lat` | integer
`lng` | integer
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `name`


