![schema_map](https://www.flickr.com/photos/193354503@N08/51262050393/in/dateposted-public/)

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