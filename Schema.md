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
|  |  |  |

# tags
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
|  |  |  |

# taggings
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
|  |  |  |


| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
|  |  |  |