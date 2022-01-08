## Database Schema

### users

| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | not null, primary key |
| username       | varchar(50)  | not null, unique      |
| email          | varchar(255) | not null, unique      |
| hashedPassword | varchar(50)  | not null              |
| createdAt      | timestamp    | not null              |
| updatedAt      | timestamp    | not null              |