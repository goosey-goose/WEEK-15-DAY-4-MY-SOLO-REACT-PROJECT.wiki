![schema_map](https://flic.kr/p/2m6RpD4)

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