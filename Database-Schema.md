## users

| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| name           | varchar(50)  | not null              |
| username       | varchar(50)  | not null, unique      |
| email          | varchar(255) | not null, unique      |
| hashedPassword | varchar(50)  | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |

## images

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| albumId     | integer   | allow null, foreign key |
| imageUrl    | varchar   | not null              |
| content     | text      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

`userId` references users table, `albumId` references albums table, future feature

## comments - future feature

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| imageId     | integer   | not null, foreign key |
| comment     | text      | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

`userId` references users table, `imageId` references images table


## albums - future feature

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | varchar   | not null              |
| createdAt   | timestamp | not null              |
| updatedAt   | timestamp | not null              |

`userId` references users table