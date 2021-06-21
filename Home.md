![schema_map](https://i.ibb.co/zN86vMC/schema-map.png)

# Database Schema

## `users`

| column | data type | details |
| ---| --- | --- |
| id | integer | not null, primary key |
| user | string | not null, unique |
| email   | string | not null, unique |
| hashedPassword | string (binary) | not null |
| bio   | string | not null |
| **profilePicLink | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |



* `userId` references `users` table
* `tvShowId` references `tvShows` table