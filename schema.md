# Postgres Database Schema

## users


|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on username, unique: true
* index on email, unique: true

## plants


|column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| notes | text | not null |
| water | datetime |  |
| hidden | boolean | not null, default: true |
| image | string | not null, default: "https://placeimg.com/320/240/nature" |
| user_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on name
* user_id references users
* index on user_id
