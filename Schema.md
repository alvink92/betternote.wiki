# Database Schema

## users
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
|created_at | datetime | not null |
|updated_at | datetime | not null |

# notes
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | not null, primary key |
| author_id | integer | not null, indexed, foreign key |
| notebook_id | integer | not null, indexed, foreign key |
| title | string | not null |
| body | text |  |
|created_at | datetime | not null |
|updated_at | datetime | not null |

* ```author_id``` references user
* ```notebook_id``` references notebook
* index on ```[:notebook_id, :title], unique: true```

# notebooks
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | primary key |
| owner_id | integer | indexed, not null, foreign key|
| title | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

* ```owner_id``` references user
* index on ```[:owner_id, :title], unique: true```

# tags
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | primary key |
| owner_id | integer | indexed, not null, foreign key|
| name | string | not null |
|created_at | datetime | not null |
|updated_at | datetime | not null |

* ```owner_id``` references user
* index on ```[:owner_id, :name], unique: true```

# taggings
| column name   | data type     | details    |
| ------------- | ------------- | ---------- |
| id | integer | primary key |
| note_id | integer | indexed, foreign key |
| tag_id | integer | indexed, foreign key |
|created_at | datetime | not null |
|updated_at | datetime | not null |

* ```note_id``` references note
* ```tag_id``` references tag
* index on ```[:note_id, :tag_id], unique: true```