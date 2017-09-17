# Database Schema

## users
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
|created_at | datetime | not null
updated_at | datetime | not null

# notes
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
|  |  |  |
| id | integer | not null, primary key |
| title | string | not null |
| body | string |  |
| author_id | integer | not null, indexed, foreign key |
|created_at | datetime | not null
updated_at | datetime | not null

# notebooks
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | primary key |
| title | string | not null |

# tags
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | primary key |
| name | string | not null, unique |

# taggings
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | primary key |
| note_id | integer | indexed, foreign key |
| tag_id | integer | indexed, foreign key |


| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
|  |  |  |