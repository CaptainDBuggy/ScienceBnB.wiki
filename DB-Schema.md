# DB Diagram
![Untitled (4)](https://user-images.githubusercontent.com/100966144/176546755-7d13bd1c-fcb6-470e-a093-b9222673a779.png)




# Users Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| scientist          | boolean   | not null              |
| username           | string    | not null, unique      |
| email              | string    | not null, unique      |
| hashed_password    | string    | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Tests Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId            | integer   | not null, Foreign key |
| address            | string    | not null, unique      |
| city               | string    | not null, unique      |
| state              | string    | not null              |
| country            | string    | not null              |
| name               | string    | not null              |
| details            | string    | not null              |
| pay                | decimal   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Enlist Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| testId            | integer   | not null, Foreign key |
| userId            | integer   | not null, Foreign key |
| startDate          | datetime  | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Reviews Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| userId            | integer   | not null, Foreign key |
| testId            | integer   | not null, Foreign key |
| review             | string    | not null              |
| rating             | integer   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |
