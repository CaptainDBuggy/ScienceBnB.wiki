# DB Diagram
![Untitled (2)](https://user-images.githubusercontent.com/100966144/175720687-8da411b3-6159-4d51-a9c2-5d712af0a939.png)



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
| usersId            | integer   | not null, Foreign key |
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
| testsId            | integer   | not null, Foreign key |
| usersId            | integer   | not null, Foreign key |
| startDate          | datetime  | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Reviews Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| usersId            | integer   | not null, Foreign key |
| testsId            | integer   | not null, Foreign key |
| review             | string    | not null              |
| rating             | integer   | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |

# Images Table

| column name        | data type | details               |
|--------------------|-----------|-----------------------|
| id                 | integer   | not null, primary key |
| testsId            | integer   | not null, Foreign key |
| url                | string    | not null              |
| createdAt          | timestamp | not null              |
| updatedAt          | timestamp | not null              |