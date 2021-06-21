[[<a data-flickr-embed="true" href="https://www.flickr.com/photos/193354503@N08/51262050393/in/dateposted-public/" title="Screenshot 2021-06-21 085203"><img src="https://live.staticflickr.com/65535/51262050393_fa0fd59d64_b.jpg" width="1024" height="630" alt="Screenshot 2021-06-21 085203"></a><script async src="//embedr.flickr.com/assets/client-code.js" charset="utf-8"></script>]]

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